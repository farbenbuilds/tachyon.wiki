[Home](Home) > PubSub

# PubSub

`tachyon.pubsub` is a bounded, zero-allocation topic hub for application-layer
fanout. It is not a wire extension: each delivery is a normal WebSocket frame
queued through the subscriber's connection.

## What it is

The hub keeps:

- an open-addressed topic index;
- stable topic rows and subscription rows;
- a fixed-stride topic-name arena.

It never allocates, opens I/O, or owns a queue. Publishing walks one topic's
intrusive subscriber list and gives each eligible subscriber a fresh
`MessageWriter`. That writer queues one FIN frame into the subscriber's bounded
transmit ring through `enqueue_frame`.

The hub never flushes. A delivery is a successful enqueue, not a wire
acknowledgement. The caller flushes each subscriber connection. Topic names are
exact, case-sensitive byte strings; they are not normalized.

## Storage sizing

Signature summary from `src/pubsub.zig`; not a standalone program:

```zig
pub fn required_name_bytes(topic_capacity: usize, max_topic_len: u32) InitError!usize;
pub fn required_index_capacity(topic_capacity: usize) InitError!usize;

pub const Storage = struct {
    topics: []TopicSlot,
    subscriptions: []SubscriptionSlot,
    names: []u8,
    topic_index: []TopicIndexSlot,
};
```

- `names.len` must equal `topics.len * Options.max_topic_len` exactly.
- `topic_index.len` must be a power of two and at least
  `required_index_capacity(topics.len)`.
- `required_index_capacity` returns the least power of two greater than or equal
  to twice the topic capacity.
- `required_name_bytes` rejects a zero capacity or zero name length and reports
  `error.SizeOverflow` on multiplication overflow.
- All storage regions must be disjoint from each other.

This setup fits a function body. Eight topics with 32-byte names need a
256-byte arena and a 16-slot index. The array layout follows
`tests/pubsub-test/hub_core_test.zig`. The arrays and `try` require a surrounding
function; this is an excerpt, not a standalone file:

```zig
const topic_capacity = 8;
const max_topic_len = 32;
const subscription_capacity = 64;

var topics: [topic_capacity]tachyon.pubsub.TopicSlot = undefined;
var subscriptions: [subscription_capacity]tachyon.pubsub.SubscriptionSlot = undefined;
var names: [topic_capacity * max_topic_len]u8 = undefined;
var topic_index: [16]tachyon.pubsub.TopicIndexSlot = undefined;

var hub = try tachyon.pubsub.Hub.init(.{
    .topics = &topics,
    .subscriptions = &subscriptions,
    .names = &names,
    .topic_index = &topic_index,
}, .{ .max_topic_len = max_topic_len });
```

## Init

`Hub.init(storage, options)` validates:

- `topics.len` is non-zero and fits in `u32`;
- `subscriptions.len` is non-zero and fits in `u32`;
- `max_topic_len` is non-zero;
- `names.len` is exactly the required arena size;
- `topic_index.len` is a power of two and at least the required minimum;
- storage regions do not alias.

It then initializes the free lists and index. Failures are
`InvalidTopicCapacity`, `InvalidSubscriptionCapacity`, `InvalidNameCapacity`,
`InvalidIndexCapacity`, `AliasedStorage`, or `SizeOverflow`.

Storage must keep a stable address and outlive the hub and all subscriptions. A
connection pointer stored in a subscription must also keep a stable address.

## Subscribe and unsubscribe

Signature summary from `src/pubsub.zig`; not a standalone program:

```zig
pub fn Hub.subscribe(
    self: *Hub,
    ws: *connection.WebSocket,
    name: []const u8,
) SubscribeError!SubscribeResult;

pub fn Hub.unsubscribe(self: *Hub, ws: *connection.WebSocket, name: []const u8) Error!void;
pub fn Hub.unsubscribe_all(self: *Hub, ws: *connection.WebSocket) Error!usize;
```

- `subscribe` copies the topic name into hub storage.
- Duplicate subscribe is idempotent and returns `added = false` before any
  capacity check.
- Both capacities are checked before a new topic is allocated, so a full
  subscription table never leaves an orphan topic.
- Empty names return `error.EmptyTopic`; long names return
  `error.TopicTooLong`.
- When a new topic name would be copied, a name overlapping hub storage returns
  `error.AliasedTopicName`. Subscribing to an existing topic returns before the
  copy and alias check.
- `unsubscribe` returns `error.TopicNotFound` or `error.NotSubscribed` when the
  pair does not exist. The last unsubscribe removes the topic.
- `unsubscribe_all` removes every subscription for one connection and returns
  the count.

`TopicInfo.name` borrows hub storage until the topic is removed. A `TopicId` is a
stable slot id, but a removed id may be reused by a later topic.

## Publish

Signature summary from `src/pubsub.zig`; not a standalone program:

```zig
pub fn Hub.publish(
    self: *Hub,
    name: []const u8,
    payload: []u8,
    kind: MessageKind,
) PublishError!PublishResult;

pub fn Hub.publish_from(
    self: *Hub,
    sender: ?*connection.WebSocket,
    name: []const u8,
    payload: []u8,
    kind: MessageKind,
) PublishError!PublishResult;
```

`publish` has no sender exclusion. `publish_from` excludes the exact `sender`
pointer. Matching is by pointer, not by an application identity.

Each delivered subscriber receives one complete FIN frame through the strict
`MessageWriter.write` path. Every eligible subscriber is offered a frame;
skipped results are reported instead. Pub/sub payloads are never RSV1 and are
never compressed automatically. Text is not UTF-8 validated by the hub or by
`MessageWriter`; validate at the application boundary if required.

The hub borrows the payload for the duration of the call. Every queued frame
keeps borrowing it until that subscriber flushes, so do not modify or free it
before those flushes. The payload must not alias hub storage or the hub object;
overlap with a subscriber's connection storage is reported for that subscriber
as `InvalidLength` by `enqueue_frame`.

This excerpt follows the subscribe and publish pattern in
`tests/pubsub-test/publish_test.zig`; `hub` and `ws` are already initialized,
and the caller flushes after publishing:

```zig
_ = try hub.subscribe(&ws, "room");

var payload = [_]u8{ 'h', 'i' };
_ = try hub.publish("room", &payload, .text);
try ws.flush();
```

## Result accounting

`PublishResult` reports one fanout:

| Field | Meaning |
| --- | --- |
| `topic_id` | Topic that was published. |
| `matched` | Eligible subscribers after sender exclusion. |
| `delivered` | Frames successfully enqueued. |
| `skipped` | `matched - delivered`. |
| `backpressured` | Skipped with `WouldBlock` or `QueueFull`. |
| `closed` | Skipped with `ConnectionClosed`. |
| `first_error` | First delivery error in list order, for diagnostics. |
| `is_complete()` | True when `skipped == 0`. |

A skipped subscriber does not mutate the registry. Inspect the result when you
need to know whether every subscriber accepted the frame. A `WouldBlock` skip is
retryable after the affected connection flushes; a closed subscriber needs
application cleanup.

## Reentrancy

Mutating calls are rejected with `error.PublishInProgress` while a publish walks
a topic list. This includes nested `subscribe`, `unsubscribe`, `unsubscribe_all`,
`publish`, and `publish_from`. Read-only queries such as `is_subscribed`,
`topic_info`, `topic_count`, and `subscription_count` are allowed.

The hub is not synchronized. The caller serializes access.

## Connection lifetime

- Keep every subscribed `*connection.WebSocket` alive and at a stable address
  until it unsubscribes.
- Call `unsubscribe_all` before destroying a connection or moving hub storage.
- Keep the hub storage arrays alive for the hub's lifetime.
- Topic names copied by `subscribe` borrow hub storage, not the caller's slice.
- Publishing does not keep the hub alive; the hub object and its storage must
  outlive the call.

## Limits

The hub has no persistence, no wildcard subscriptions, and no cross-hub
delivery. It does not retry a skipped subscriber. Capacity is fixed at init;
there is no growth path and no allocation.

The root module aliases the hub surface as `PubSubHub`, `PubSubStorage`,
`PubSubOptions`, `PubSubTopicId`, `PubSubSubscribeResult`, and
`PubSubPublishResult`.

## Next

Continue to [Testing and Autobahn](Testing-and-Autobahn) to run the local suite
and the configured integration fixture.

Related: [Backpressure](Backpressure), [Messages and Streaming](Messages-and-Streaming),
[Testing and Autobahn](Testing-and-Autobahn).

## Repository references

- [src/pubsub.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/pubsub.zig)
- [src/stream.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/stream.zig)
- [tests/pubsub-test/](https://github.com/farbenbuilds/tachyon/tree/main/tests/pubsub-test)
- [tests/backpressure-test/](https://github.com/farbenbuilds/tachyon/tree/main/tests/backpressure-test)

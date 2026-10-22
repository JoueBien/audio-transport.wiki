An important part of any audio system server is keeping track of clients and what they have requested to recieve updates about. To support this functionality this library provides `SubscriberList`.

`SubscriberList` will periodically check for newly added clients, keep track which client have asked for updates and remove clients when there subscriptions have exceeded there valid time.

# Starting the subscriber list

```typescript
import { SubscriberList } from "@joue-bien/audio-transport/utils/subscriber-list";

const list = new SubscriberList({
  stepInterval: 100,
  stepActions: 50,
});
```

- `stepInterval` sets how often to check the subscriptions are still valid (not expired). Defaults to 100 milliseconds.
- `stepActions` sets how many actions during a validation check cycle should be preformed. Defaults to process 50 add/remove subscriber evens.

Setting `stepInterval`/`stepActions` adjusts the performance of the list. A shorter `stepInterval` will decrease the time the server has to process data and respond to clients. A larger `stepActions` will decrease the time the server has to process data and respond to clients.

In cases where a server has many clients and a lot of data procesing it is recommended to split up message handling, subscriper responces and the subscription list on to there own threads. 

# Adding a subscribed client to the list

```typescript
list.addSubscriber({
  remoteAddress: "10.10.01.10", // The IP address of the client.
  remotePort: 9000, // The Port the client expects replies on.
  reason: "/sub/meter1", // A string representing what data the client wants to receive messages about.
  expiresIn: 10 * 1000, // When to expire the subscription in milliseconds.
});
```

# Getting a list of clients that have subscribed to the same reason

```typescript
const subscriptions = list.getSubscribersByReason("/sub/meter1");
```

# Getting a list of clients that have the same IP address

```typescript
const subscriptions = list.getSubscribersByRemoteAddress("10.10.01.10");
```

# Getting a list of clients that are expecting messages on the same port

```typescript
const subscriptions = list.getSubscribersByRemotePort(9000);
```

# Getting a list of all subscriptions

```typescript
const subscriptions = list.subscribers;
```

# Clean up

`SubscriberList` provides a destructor to clean up the `SubscriberList` internal timers. You can also call the `SubscriberList` abort controller to clean up as well. Once the destructor or abort controller has been called on a `SubscriberList` instance it is done and ready to be trash collected.

```typescript
list.destructor();

list.cleanUpController.abort();
```

# Known limits

## Speed

In cases where a server has many clients and a lot of data procesing it is recommended to split up message handling, subscriper responces and the subscription list on to there own threads.

## Connection limits

`SubscriberList` does not support any sort of back off or connected client limits. This feature may be added at a later date.
# Transport as a Client

## Connecting

```typescript
import { UdpTransport } from "@joue-bien/audio-transport";

// Set up the UDP client.
const client = new UdpTransport({
  remotePort: 9000, // Remote port to send messages to.
  remoteAddress: "192.168.1.40", // Remote IP address to send messages to.
  responsePort: 1023, // Port for the remote OSC server to reply to.
});
const cleanUpController = await client.connect();
```

## Sending messages

A connected transport can send messages to a remote server.

```typescript
client.send(buffer);
```

# Transport as a Server

## Start listening

```typescript
import { UdpTransport } from "@joue-bien/audio-transport";

// Set up the UDP server to listen on a port.
const server = new UdpTransport({
  responsePort: 1023, // Port for incoming messages to talk to.
});
const cleanUpController = await server.listen();
```

## Responding to messages

When the transport is listening it can send messages back to any clients that have sent it messages.

```typescript
// Sending a message to a known client.
await server.respond({
  msg: buffer,
  remoteAddress: "localhost",
  remotePort: 9000,
});

// Sending a message to a client that sent the server a message.
const cleanUp = transport.onMessage((msg, rinfo) => {
  console.log(msg, rinfo);
  const { address, port } = rinfo;

  server.respond({
    msg: buffer,
    remoteAddress: address,
    remotePort: port,
  });
});
```

# Listening for messages

Both the server and client can listen for messages.

### On message

`onMessage` is used to add function that is called when any message is received.

```typescript
const cleanUp = transport.onMessage((msg, rinfo) => {
  console.log(msg, rinfo);
});

// Un-register the function by calling the returned clean up.
cleanUp();
```

## On a single message

`onOnceMessage` is used to add function that is called when the next message is received.

```typescript
const cleanUp = transport.onOnceMessage((msg, rinfo) => {
  console.log(msg, rinfo);
});

// Un-register the function by calling the returned clean up.
cleanUp();
```

# Handling errors

## On any error

Register a function to run when any error is received.

```typescript
const cleanUp = transport.onError((error) => {
  console.log(error);
});

// Un-register the function by calling the returned clean up.
cleanUp();
```

## On single error

Register a function to run when the next error is received.

```typescript
const cleanUp = transport.onOnceError((error) => {
  console.log(error);
});

// Un-register the function by calling the returned clean up.
cleanUp();
```

# Disconnecting

To stop listeners and to release the response/remote ports you need to call abort on the transports abort controller.

```typescript
transport.cleanUpController.abort();
```

Once the UDP transport has been aborted the transport is done and ready to be trash collected. If you want to re-establish a connection or change/update a connection you must create a new instance.

If you try to add a new message listener or send a message with an aborted transport an error will be returned instead.
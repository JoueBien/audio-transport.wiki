## Testing

You can set up a client in a test by using `setupClient`. You can set up a server in a test by using `setupServer`.

`setupClient` and `setupServer` does all the hard work of setting up a client or server in ViTest and cleaning it back up after the test is done for you.


```typescript
import { setupClient, setupServer } from "@joue-bien/audio-transport/testing/vitest";

describe("OscTransport", () => {
  const { getCurrentClient, clientOnSpy } = setupClient();
  const { getCurrentServer, serverOnSpy } = setupServer();

  it("sends a message", async () => {
    const client = getCurrentClient();
    const server = getCurrentServer();
    await client.connect();
    await server.listen();
  });
});
```
Available in version 3.0.0 and up.
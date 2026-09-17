A mock is included to help with the writing of tests.
A good example can be found in this packages `src/UdpTransport.spec.ts` file.

```typescript
import { mockUdpServer, type MockUdpServer } from "@joue-bien/audio-transport";

let serverPtr: MockUdpServer;

describe("UdpTransport", () => {
  beforeAll(async () => {
    serverPtr = await mockUdpServer();
  });

  afterAll(() => {
    // Make sure to clean up, otherwise your test will leak & leave sockets open.
    serverPtr.controller.abort();
  });
});
```
Use `timestamp.nowRTP` to generate a timestamp suitable for use with RTP Midi.

The timestamp value is returned as a bigInt (64bit int).

```typescript
import { timestamp } from "@joue-bien/audio-transport";

const nowTime = timestamp.nowRTP();
```
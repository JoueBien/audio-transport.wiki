Use `timestamp.nowRTP64Bit` to generate a timestamp suitable for use with RTP Midi.

The timestamp value is returned as a bigInt (64bit int).
When converting to a buffer you must this vaule using an unsinged intiger encoder.

```typescript
import { timestamp } from "@joue-bien/audio-transport";

const nowTime = timestamp.nowRTP64Bit();
```

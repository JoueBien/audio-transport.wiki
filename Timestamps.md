## nowRTP64Bit
Use `timestamp.nowRTP64Bit` to generate a timestamp suitable for use with RTP Midi.

The timestamp value is returned as a bigInt (64bit int).
When converting to a buffer you must encode this value using an unsinged integer encoder.

```typescript
import { timestamp } from "@joue-bien/audio-transport";

const nowTime = timestamp.nowRTP64Bit();
```

## nowRTP64Bit
Use `timestamp.nowRTP32Bit` to generate a timestamp suitable for use with RTP Midi.

The timestamp value is returned as a 32bit int. The value consist of the lower 32 bits of a 64 bit timestamp.
When converting to a buffer you must encode this value using an unsinged integer encoder.

```typescript
import { timestamp } from "@joue-bien/audio-transport";

const nowTime = timestamp.nowRTP32Bit();
```
Available in "2.0.1" or higher.
# Encoders

This library includes several utilities to encode values into a buffer that can be sent in messages.

> **A note on Buffer**: Buffer may not always align to single bytes. It may instead align to 4 or 8 bytes which can cause a number of issues with this packages decoders. The decoders assume the input of bytes is always single byte aligned. I recommend shallow copying any raw Buffers into to Unit8Array with `new Unit8Array(buffer);` to avoid any unexpected errors. You will also need to convert other sizes of Unit Arrays to Unit8Array for these functions to work correctly.

## Encoding integers (Signed)

Encoded positive/negative integers.

```typescript
import { intEncoder } from "@joue-bien/audio-transport";

// Encoded to 4 bytes.
const buffer = intEncoder.encode(123);

// Encoded to 1 byte.
const buffer = intEncoder.encode8Bit(123);

// Encode to 2 bytes
const buffer = intEncoder.encode16Bit(4000);

// Encoded a number/bigInt into 8 bytes.
const buffer = intEncoder.encode64Bit(BigInt(123));
```

## Encoding integers (Unsigned)

In the case you need all the encoded bits to be a positive number use the unsigned version.
es2020 envirnment or later is required to support encoding and decoding unsigned BigInt values.

```typescript
import { unsignedIntEncoder } from "@joue-bien/audio-transport";

// Encoded to 4 bytes.
const buffer = unsignedIntEncoder.encode(123);

// Encoded to 1 byte.
const buffer = unsignedIntEncoder.encode8Bit(123);

// Encode to 2 bytes
const buffer = unsignedIntEncoder.encode16Bit(4000);

// Encoded a number/bigInt into 8 bytes.
const buffer = unsignedIntEncoder.encode64Bit(BigInt(123));
```

## Encoding floats

```typescript
import { floatEncoder } from "@joue-bien/audio-transport";

// Encoded to 4 bytes.
const buffer = floatEncoder.encode(123.1);
```

## Encoding strings

```typescript
import { stringEncoder } from "@joue-bien/audio-transport";

// Encoded to 4 byte aligned. Padding is added to the end of strings to align the string to 4 byte blocks.
// Encoded to 16 bytes.
const buffer = stringEncoder.encodePadded("this is string");

// Encoded characters into a buffer.
// Encoded to 2 bytes.
const buffer = stringEncoder.encodeChars("th");

// Take a regular string and add a null terminator, before encoding it into a buffer.
// Encoded to 15 bytes - the last byte is null (0).
const buffer = stringEncoder.encodeTerminated("this is string");
```

## Encoding buffers

```typescript
import { bufferEncoder } from "@joue-bien/audio-transport";
// Encode buffer into single value. The buffers size is prefixed as a 4 byte int. Padding is added to the end of buffer to align it to 4 byte blocks.
bufferEncoder.encodePadded(
  // Any buffer data.
  Buffer.concat([
    intToBuffer(12134),
    floatToBuffer(1234.1234),
    stringToPaddedBuffer("athing"),
  ]),
);
```

# Decoders

This library includes several utilities to decode values from a buffer into a value.

Each decoder will return a unit8Array that contains the value of the buffer with the value removed. This allows you to chain decoders together to get multiple values.

## Decoding integers (Signed)

Decoding positive/negative integers.

> **Note** in versions before 1.0.0, the int encoders used a mix of signed and unsigned which caused issues decoding/encoding values.

```typescript
import {
  decodeAndPopInit,
  decodeAndPopInit8Bit,
  decodeAndPopInt64Bit,
  decodeAndPopInit16Bit,
} from "@joue-bien/audio-transport";

// Decode an int, stored in 4 bytes.
const { number, unit8Array } = decodeAndPopInit(buffer);

// Decode an int, stored in 1 byte.
const { number, unit8Array } = decodeAndPopInit8Bit(buffer);

// Decode an int, stored in 2 bytes.

const { number, unit8Array } = decodeAndPopInit16Bit(buffer);

// Decode an bigInt, stored in 8 bytes.
const { number, unit8Array } = decodeAndPopInt64Bit(buffer);
```

## Decoding integers (Unsigned)

In the case you need all the decoded bits to be a positive number use the unsigned version.
es2020 envirnment or later is required to support encoding and decoding unsigned BigInt values.

```typescript
import {
  decodeAndPopUnsignedInit,
  decodeAndPopUnsignedInit8Bit,
  decodeAndPopUnsignedInit16Bit,
} from "@joue-bien/audio-transport";

// Decode an int, stored in 4 bytes.
const { number, unit8Array } = decodeAndPopUnsignedInit(buffer);

// Decode an int, stored in 1 byte.
const { number, unit8Array } = decodeAndPopUnsignedInit8Bit(buffer);

// Decode an int, stored in 2 bytes.
const { number, unit8Array } = decodeAndPopUnsignedInit16Bit(buffer);

// Decode an bigInt, stored in 8 bytes.
const { number, unit8Array } = decodeAndPopUnsignedInt64Bit(buffer);
```

## Decoding floats

```typescript
import { decodeAndPopFloat } from "@joue-bien/audio-transport";
// Decode a float stored, in 4 bytes.
const { number, unit8Array } = decodeAndPopFloat(buffer);
```

## Decoding strings

```typescript
import {
  decodeAndPopPaddedString,
  decodeAndPopChars,
  decodeAndPopTerminatedString,
} from "@joue-bien/audio-transport";

// Decode a string, string aligned and padded to 4 byte blocks.
const { 
  str, 
  unit8Array,
  popped, // How many bytes were popped including the padding.
} = decodeAndPopPaddedString(buffer);

// Decode 2 characters into a string
const { str, unit8Array } = decodeAndPopChars(buffer, 2);

// Decode a string with a null terminator at the end.
const { 
  str, 
  unit8Array,
  popped, // How many bytes were popped including the null terminator.
} = decodeAndPopTerminatedString(buffer);
```

## Decoding buffers

```typescript
import { decodeAndPopPaddedBuffer } from "@joue-bien/audio-transport";
// Decode a blob into a unit 8 array. Note the size of the buffer must be a 4 byte int at the start of the input buffer.
const { blob, unit8Array } = decodeAndPopPaddedBuffer(buffer);
```


## Decoding bytes

`decodeAndPopBytes` is used to access arbitrary number of bytes at the start of a buffer.
This is particularly useful if you need to remove padding or decode bits.

```typescript
import {
  decodeAndPopBytes
} from "@joue-bien/audio-transport";

const { bytes, unit8Array } = decodeAndPopBytes(buf2, 2);
```

`decodeAndPopTerminatedBytes` is use to decode an arbitrary number of bytes that are terminated with a known byte.

```typescript
import {
  decodeAndPopTerminatedBytes
} from "@joue-bien/audio-transport";

const {
  bytes, // Bytes before the terminator
  unit8Array, // Remainder bytes after the terminator
  popped, // How many bytes were popped including the terminator
} = decodeAndPopTerminatedBytes({
  unit8Array: Uint8Array.from([1, 2, 247, 3, 4]),
  terminator: 247,
});
```



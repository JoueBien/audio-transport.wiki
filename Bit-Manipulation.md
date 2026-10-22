
Javascript does not have a good way to manipulate bits with in a byte without using bit wise operators. To make it easy to assign bits within bytes and words this library supports representing a series of bits in a `SBitsArray`.

```typescript
import { SBitsArray } from "@joue-bien/audio-transport/utils/sbit-array";

const bits: SBitsArray = new SBitsArray();
bits[0] = "1";
bits[0] = "0";
// Results an array like object ["1", "0"].
```

# Generating SBitsArray from other types

```typescript
import { SBitsArray } from "@joue-bien/audio-transport/utils/sbit-array";
// From a string representing a byte.
const bits = SBitsArray.from("11111111");

// From an array of string bytes.
const bits = SBitsArray.from(["11111111", "11111111"]);

// From a Unit8Array.
const bits = SBitsArray.from(Uint8Array.from([255, 255]));

// From a ArrayBuffer.
const bits = SBitsArray.fromArrayBuffer(Uint8Array.from([255, 255]).buffer);

// From an array of strings.
const bits = SBitsArray.from(["1", "0", "1"]);

// From an existing SBitsArray.
const bits = SBitsArray.from(new SBitsArray());
```

# Joining multiple SBitsArray into a single SBitsArray

```typescript
import { SBitsArray } from "@joue-bien/audio-transport/utils/sbit-array";
const bits = SBitsArray.concat([
  SBitsArray.from("11111111"),
  SBitsArray.from("00000000"),
  SBitsArray.from("11111111").toSBits(),
  SBitsArray.from("00000000").toSBits(),
]);
```

# Getting the number of bits stored

```typescript
import { SBitsArray } from "@joue-bien/audio-transport/utils/sbit-array";
const bits = SBitsArray.concat([
  SBitsArray.from("11111111"),
  SBitsArray.from("00000000"),
]);
const noOfBitsInt = bits.length;
// outputs 16.
```

# Getting the number of bytes that can be filled

Note if the length of bits is not divisible by 8, the remainder bits will be left out from this calculation.

```typescript
import { SBitsArray } from "@joue-bien/audio-transport/utils/sbit-array";
const bits = SBitsArray.concat([
  SBitsArray.from("11111111"),
  SBitsArray.from("00000000"),
]);
const noOfBitsInt = bits.byteLength;
// outputs 2.
```

# Converting back to bytes

```typescript
import { SBitsArray } from "@joue-bien/audio-transport/utils/sbit-array";
const bits = SBitsArray.concat([
  SBitsArray.from("11111111"),
  SBitsArray.from("00000000"),
]);

const buffer = bits.buffer; // Outputs ArrayBuffer.
const buffer = bits.unit8Array; // Outputs Unit8Array.
```

# Aligning to bytes.

As `.buffer` and `.unit8Array` will drop bits if they don't fit into bytes. To avoid this behaviour we can fill in the missing bits with `alignBytes` or `alignToBytes` so that all the bits get included when converting back to buffer or a unit array. `alignBytes` will add zeros to the the `SBitsArray` it's called on. `alignToBytes` creates a deep copy and adds the zeros padding to the copy.

```typescript
import { SBitsArray } from "@joue-bien/audio-transport/utils/sbit-array";
const bits = SBitsArray.concat([["1", "1"]]);
console.log(bits.length); // outputs 2

const buffer = bits.buffer; // Outputs empty buffer.
const buffer = bits.unit8Array; // Outputs empty Unit8Array.

// Mutate original object to
// ["0", "0", "0", "0", "0", "1", "1"]
bits.alignBytes(); // deep pads bits
console.log(bits.length); // outputs 8

const buffer = bits.buffer; // Outputs [3] as buffer.
const buffer = bits.unit8Array; // Outputs [3] as Unit8Array.

// Create a deep copy and mutate copy to
// ["0", "0", "0", "0", "0", "1", "1"]
const deepCopy = bits.alignToBytes(); // deep pads bits
console.log(deepCopy.length); // outputs 8

const deepCopy = bits.buffer; // Outputs [3] as buffer.
const deepCopy = bits.unit8Array; // Outputs [3] as Unit8Array.
```

# Comparing an SBitsArray

The `.equals` function provides a way to check whether the values within two `SBitsArray` match. This is a deep equality rather than checking whether the two references match.

Using `from` and `to`, you can also check whether a sub-portion of the two `SBitsArray` match.

```ts
one.equals(one); // true
one.equals(two); // false
two.equals(three); // true
two.equals(three, { from: 0, to: 4 }); // true

// Different size sub array
two.equals(four, { from: 4, to: 7 }); // true
two.equals(four, { from: 0, to: 0 }); // true

// With no from
two.equals(four, { to: 4 }); // true

// With no to
two.equals(four, { from: 1 }); // false
```

**Note**: `.equals`  is designed for speed. It doesn't validate whether `from` and `to` are within bounds or if `to` is larger than `from`. Providing bad input may result in undefined behaviour. 


# Endianness

An `SBitsArray` that represents floats or integers will need to have there buffer or Unit8Array reversed to get the bits in the correct order.
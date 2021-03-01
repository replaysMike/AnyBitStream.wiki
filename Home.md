# AnyBitStream

Work with bits efficiently in a stream using standard streams and extending BinaryReader/BinaryWriter.

## Description

AnyBitStream is an efficient stream based class for working with data at the bit level. It supports non-standard numeric types such as `Int2` to `Int7`, `Int10,Int12,Int24,Int48` and is perfect for working with network protocols or general bit-packing operations.

## Installation
Install AnyBitStream from the Package Manager Console:
```
PM> Install-Package AnyBitStream
```

## Usage

```csharp
using AnyBitStream;

var buffer = new byte[64] { // some byte data };
var stream = new BitStream(buffer);
var reader = new BitStreamReader(stream);

// read a 12 byte header
var header = new MyHeader {
  Marker = reader.ReadInt4(),
  ContinuityId = reader.ReadInt3(),
  IsValid = reader.ReadBit(),
  Length = reader.ReadInt32()
};
// read in some bytes
var data = reader.ReadBytes(header.Length);
```

### Unaligned vs Aligned bytes

By default, the `BitStream` will not allow unaligned data to be read/written. For example, if you've read 5 bits and then try to read a byte an exception will be thrown. Because you tried to read a byte that doesn't reside on a byte boundary (8 bits) it doesn't want to give you potentially bad data. However sometimes this behavior is desired with certain bit packing formats. 

To enable reading/writing unaligned data:
```csharp
// via constructor(s) on the stream
var stream = new BitStream(true);
var stream = new BitStream(buffer, writable: true, allowUnalignedOperations: true);
// via property
stream.AllowUnalignedOperations = true;
// also available via the reader/writers
var reader = new BitStreamReader(stream, leaveOpen: true, allowUnalignedOperations: true);
var writer = new BitStreamWriter(stream, leaveOpen: true, allowUnalignedOperations: true);
```

### Unaligned data examples

Below is a simple example of writing unaligned data. Here we show you can write bits as you need, then get the resulting byte array:

```csharp
var stream = new BitStream(allowUnalignedOperations: true);
var writer = new BitStreamWriter(stream);
writer.WriteBits(2, 4); // write the value 2 using 4 bits
writer.WriteBit(1); // write the value 1 using 1 bits
writer.WriteBits(15, 5); // write the value 15 using 5 bits
// 10 bits have been written
var bytes = stream.ToArray();
Assert.AreEqual(2, bytes); // 10 bits written, followed by 6 padding bits = 2 bytes

var reader = new BitStreamReader(bytes);
var value = 0;
value = reader.ReadBits(4); // 2
value = reader.ReadBit();   // 1
value = reader.ReadBits(5); // 15
value = reader.ReadBits(6); // 0, remainder bits
```

Here we show you can also write some bits, then write some bytes to the array unaligned:
```csharp
var stream = new BitStream(allowUnalignedOperations: true);
var writer = new BitStreamWriter(stream);
writer.WriteBits(25, 4); // write the value 25 using 6 bits
writer.WriteBytes(new byte[] { 0xFF, 0x01, 0xCC, 0xAA }); // write 4 bytes
var bytes = stream.ToArray();

// note that the length will be 5 bytes (6 bits + 4 bytes)
Assert.AreEqual(bytes.Length, 5);
// note that the values of the bytes are different. We wrote unaligned data which changed the values
CollectionAssert.AreEqual(new byte[] { 0xFE, 0x07, 0x30, 0xAB, 0x02 }, bytes);
```

if the above was not desired behavior, you'd want to align the bits to a byte boundary before writing the byte array using any of the following methods:

```csharp
stream.Align(); // force the bit position to the next start byte boundary
stream.Flush(); // functionally the same as stream.Align()
stream.SkipBits(2); // skip ahead to the next byte boundary, when we are sitting at bit position 6.
```

## Custom numeric types

The library supports the following non-standard integer types: `Bit`, `Int2`, `Int3`, `Int4`, `Int5`, `Int6`, `Int7`, `Int10`, `Int12`, `Int24`, `Int48`
as well as their unsigned companions: `UInt2`, `UInt3`, `UInt4`, `UInt5`, `UInt6`, `UInt7`, `UInt10`, `UInt12`, `UInt24`, `UInt48`.

These types can be read by the stream reader/writers directly, and can easily be utilized in your code.

```csharp
var svalue = new Int5(13); // signed 5 bit integer with the value 13, valid range is -15 to 15
var uvalue = new UInt5(28); // unsigned 5 bit integer with the value 28, valid range is 0 to 31
svalue = (Int5)13; // explicit casting is supported
Int5.MaxValue; // 15, indicates the maximum supported value of the type
Int5.MinValue; // -15, indicates the minimum supported value of the type
```

Math operations:

```csharp
var result = new Int5(13) + 1; // 14
var overflowResult = new Int5(13) + 10; // 7! Value is too large to store as an Int5
var correctResult = (int)(new Int5(13)) + 10; // 23
```



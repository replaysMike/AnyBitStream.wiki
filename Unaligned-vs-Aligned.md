# Unaligned vs Aligned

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

## Unaligned data examples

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
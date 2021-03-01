# Custom numeric types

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
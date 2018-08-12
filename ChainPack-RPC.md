# ChainPack RPC

* [Large data transfer](Large-data-transfer)
* [Well known methods](Well-known-methods)
* [Shv access control](shv-access-control)

## RpcValue
Very similar to JSON/MessagePack, but each value can have meta information(s) attached. Meta info is of form of dictionary `int_key->RpcValue`, see `MetaIMap` type.

There are more types than JSON offers, like TimeStamp or Blob

### PackedValue
```
+---------------+------------+
| PackingSchema | PackedData |
+---------------+------------+
```
* `PackingSchema` - uint8_t
* **PackedData** - binary blob of arbitrary length interpreted according to `PackingSchema`

#### PackingSchema
```
128 80 10000000 Null
129 81 10000001 UInt
130 82 10000010 Int
131 83 10000011 Double
132 84 10000100 Bool
133 85 10000101 Blob
134 86 10000110 String
135 87 10000111 DateTime
136 88 10001000 List
137 89 10001001 Map
138 8a 10001010 IMap
139 8b 10001011 MetaIMap
140 8c 10001100 Decimal
192 c0 11000000 Null_Array
193 c1 11000001 UInt_Array
194 c2 11000010 Int_Array
195 c3 11000011 Double_Array
196 c4 11000100 Bool_Array
197 c5 11000101 Blob_Array
198 c6 11000110 String_Array
199 c7 11000111 DateTime_Array
200 c8 11001000 List_Array
201 c9 11001001 Map_Array
202 ca 11001010 IMap_Array
203 cb 11001011 MetaIMap_Array
204 cc 11001100 Decimal_Array
253 fd 11111101 FALSE
254 fe 11111110 TRUE
255 ff 11111111 TERM
```
#### Arrays
When `ARRAY_FLAG` (bit 6) is set in `PackingSchema`, than an array of this type is packed. 
```
+---------------+-------------+--------+-----+--------+
| PackingSchema | UInt length | data_1 | ... | data_n |
+---------------+-------------+--------+-----+--------+
example: Int[] = a{1,2,3}:  11000111|00000011|00000010|00000100|00000110
```

##### TERM
Special type. Terminates packed List and Map elements
##### FALSE
No packed data after *PackingSchema*. Optimization type, Used to save 1 byte when bool value is packed 
##### TRUE
No packed data after *PackingSchema*. Optimization type, Used to save 1 byte when bool value is packed 
##### Null
No packed data after *PackingSchema*. 
##### UInt
Values 0-63 are packed directly in `PackingSchema` to save one byte.

LSB is less significant byte
```
 0 ...  7 bits  1  byte  |0|x|x|x|x|x|x|x|<-- LSB
 8 ... 14 bits  2  bytes |1|0|x|x|x|x|x|x| |x|x|x|x|x|x|x|x|<-- LSB
15 ... 21 bits  3  bytes |1|1|0|x|x|x|x|x| |x|x|x|x|x|x|x|x| |x|x|x|x|x|x|x|x|<-- LSB
22 ... 28 bits  4  bytes |1|1|1|0|x|x|x|x| |x|x|x|x|x|x|x|x| |x|x|x|x|x|x|x|x| |x|x|x|x|x|x|x|x|<-- LSB
29+       bits  5+ bytes |1|1|1|1|n|n|n|n| |x|x|x|x|x|x|x|x| |x|x|x|x|x|x|x|x| |x|x|x|x|x|x|x|x| ... <-- LSB
                    n ==  0 ->  4 bytes number (32 bit number)
                    n ==  1 ->  5 bytes number
                    n == 13 -> 17 bytes number
                    n == 14 -> for future (number of bytes will be specified in next byte)
                    n == 15 -> not used because it is TERM type
```
example:
```
               2u              0x2 ... len:  1  dump:  00000010
              16u             0x10 ... len:  1  dump:  00010000
             127u             0x7f ... len:  2  dump:  10000001|01000000
             128u             0x80 ... len:  3  dump:  10000001|10000000|10000000
             512u            0x200 ... len:  3  dump:  10000001|10000010|00000000
            4096u           0x1000 ... len:  3  dump:  10000001|10010000|00000000
           32768u           0x8000 ... len:  4  dump:  10000001|11000000|10000000|00000000
         1048576u         0x100000 ... len:  4  dump:  10000001|11010000|00000000|00000000
         8388608u         0x800000 ... len:  5  dump:  10000001|11100000|10000000|00000000|00000000
        33554432u        0x2000000 ... len:  5  dump:  10000001|11100010|00000000|00000000|00000000
       268435456u       0x10000000 ... len:  6  dump:  10000001|11110000|00010000|00000000|00000000|00000000
     68719476736u     0x1000000000 ... len:  7  dump:  10000001|11110001|00010000|00000000|00000000|00000000|00000000
  17592186044416u   0x100000000000 ... len:  8  dump:  10000001|11110010|00010000|00000000|00000000|00000000|00000000|00000000
 140737488355328u   0x800000000000 ... len:  8  dump:  10000001|11110010|10000000|00000000|00000000|00000000|00000000|00000000
4503599627370496u 0x10000000000000 ... len:  9  dump:  10000001|11110011|00010000|00000000|00000000|00000000|00000000|00000000|00000000
```
##### Int
Values 0-63 are packed directly in `PackingSchema` like `64+n` to save one byte.

Signed int is stored in the same way as the unsigned one, the only difference is that the sign bit is stored at possition marked by `s`

LSB is less significant byte

s is sign bit
```
 0 ...  7 bits  1  byte  |0|s|x|x|x|x|x|x|<-- LSB
 8 ... 14 bits  2  bytes |1|0|s|x|x|x|x|x| |x|x|x|x|x|x|x|x|<-- LSB
15 ... 21 bits  3  bytes |1|1|0|s|x|x|x|x| |x|x|x|x|x|x|x|x| |x|x|x|x|x|x|x|x|<-- LSB
22 ... 28 bits  4  bytes |1|1|1|0|s|x|x|x| |x|x|x|x|x|x|x|x| |x|x|x|x|x|x|x|x| |x|x|x|x|x|x|x|x|<-- LSB
29+       bits  5+ bytes |1|1|1|1|n|n|n|n| |s|x|x|x|x|x|x|x| |x|x|x|x|x|x|x|x| |x|x|x|x|x|x|x|x| ... <-- LSB
                    n ==  0 ->  4 bytes number (32 bit number)
                    n ==  1 ->  5 bytes number
                    n == 13 -> 17 bytes number
                    n == 14 -> for future (number of bytes will be specified in next byte)
                    n == 15 -> not used because it is TERM type
```
example:
```
             4            0x4 ... len:  1  dump:  01000100
            16           0x10 ... len:  1  dump:  01010000
            64           0x40 ... len:  3  dump:  10000010|10000000|01000000
          1024          0x400 ... len:  3  dump:  10000010|10000100|00000000
          4096         0x1000 ... len:  3  dump:  10000010|10010000|00000000
         16384         0x4000 ... len:  4  dump:  10000010|11000000|01000000|00000000
        262144        0x40000 ... len:  4  dump:  10000010|11000100|00000000|00000000
       1048576       0x100000 ... len:  5  dump:  10000010|11100000|00010000|00000000|00000000
       4194304       0x400000 ... len:  5  dump:  10000010|11100000|01000000|00000000|00000000
      67108864      0x4000000 ... len:  5  dump:  10000010|11100100|00000000|00000000|00000000
     268435456     0x10000000 ... len:  6  dump:  10000010|11110000|00010000|00000000|00000000|00000000
    1073741824     0x40000000 ... len:  6  dump:  10000010|11110000|01000000|00000000|00000000|00000000
   17179869184    0x400000000 ... len:  7  dump:  10000010|11110001|00000100|00000000|00000000|00000000|00000000
   68719476736   0x1000000000 ... len:  7  dump:  10000010|11110001|00010000|00000000|00000000|00000000|00000000
  274877906944   0x4000000000 ... len:  7  dump:  10000010|11110001|01000000|00000000|00000000|00000000|00000000
 4398046511104  0x40000000000 ... len:  8  dump:  10000010|11110010|00000100|00000000|00000000|00000000|00000000|00000000
17592186044416 0x100000000000 ... len:  8  dump:  10000010|11110010|00010000|00000000|00000000|00000000|00000000|00000000
70368744177664 0x400000000000 ... len:  8  dump:  10000010|11110010|01000000|00000000|00000000|00000000|00000000|00000000
     -4 ... len:  2  dump:  10000010|01000100
    -16 ... len:  2  dump:  10000010|01010000
    -64 ... len:  3  dump:  10000010|10100000|01000000
  -1024 ... len:  3  dump:  10000010|10100100|00000000
  -4096 ... len:  3  dump:  10000010|10110000|00000000
 -16384 ... len:  4  dump:  10000010|11010000|01000000|00000000
-262144 ... len:  4  dump:  10000010|11010100|00000000|00000000
```
##### Double 
64 bit blob
example:
```
0.0:       10001000|00000000|00000000|00000000|00000000|00000000|00000000|00000000|00000000
-40000.0:  10001000|00000000|00000000|00000000|00000000|00000000|10001000|11100011|11000000
```
##### Decimal
```
+-------------+---------------+
| Int mantisa | Int precision |
+-------------+---------------+
example:
mant: 123456789, prec: -2, number: 12345678900n 10001100|01110001|00000111|01011011|11001101|00010101|10000010
mant: 123456789, prec: -1, number: 1234567890n  10001100|01110001|00000111|01011011|11001101|00010101|10000001
mant: 123456789, prec:  0, number: 123456789n   10001100|01110001|00000111|01011011|11001101|00010101|00000000
mant: 123456789, prec:  1, number: 12345678.9n  10001100|01110001|00000111|01011011|11001101|00010101|00000001
mant: 123456789, prec:  2, number: 1234567.89n  10001100|01110001|00000111|01011011|11001101|00010101|00000010
```
##### Bool
one byte, 0 - false, 1 - true
##### Blob
```
+-------------+---------+
| UInt length | data    |
+-------------+---------+
example:
x"fpowf\u0000sapofkpsaokfsa":  10001010|00010100|01100110|01110000|01101111|01110111|01100110|00000000|01110011|01100001|01110000|01101111|01100110|01101011|01110000|01110011|01100001|01101111|01101011|01100110|01110011|01100001
```
##### String
like Blob

##### DateTime
```
bit 0: has TZ flag
bit 1: has not msec part flag
```
* Take Int value `msecs since 2018-02-02`
* if msec part == 0 `val /= 1000`
* if UTC offset != 0 `val = (val << 7) + (UTC_offset_min / 15)` 
* `val <<= 2`
* set flags for TZ and msec part

note:

Current libshv implementation stores datetime msecs in `signed 57 bit int`. This covers dates from year `-2282913` to `2284931`

example:
```
d"2018-02-02 0:00:00.001"       len:  2  dump:  10001101|00000100
d"2018-02-02 01:00:00.001+01"   len:  3  dump:  10001101|10000010|00010001
d"2018-12-02 0:00:00"           len:  5  dump:  10001101|11100110|00111101|11011010|00000010
d"2018-01-01 0:00:00"           len:  5  dump:  10001101|11101000|10101000|10111111|11111110
d"2019-01-01 0:00:00"           len:  5  dump:  10001101|11100110|11011100|00001110|00000010
d"2020-01-01 0:00:00"           len:  6  dump:  10001101|11110000|00001110|01100000|11011100|00000010
d"2021-01-01 0:00:00"           len:  6  dump:  10001101|11110000|00010101|11101010|11110000|00000010
d"2031-01-01 0:00:00"           len:  6  dump:  10001101|11110000|01100001|00100101|10001000|00000010
d"2041-01-01 0:00:00"           len:  7  dump:  10001101|11110001|00000000|10101100|01100101|01100110|00000010
d"2041-03-04 0:00:00-1015"      len:  7  dump:  10001101|11110001|01010110|11010111|01001101|01001001|01011111
d"2041-03-04 0:00:00.123-1015"  len:  9  dump:  10001101|11110011|00000001|01010011|00111001|00000101|11100010|00110111|01011101
d"1970-01-01 0:00:00"           len:  7  dump:  10001101|11110001|10000001|01101001|11001110|10100111|11111110
d"2017-05-03 5:52:03"           len:  5  dump:  10001101|11101101|10101000|11100111|11110010
d"2017-05-03T15:52:03.923Z"     len:  7  dump:  10001101|11110001|10010110|00010011|00110100|10111110|10110100
d"2017-05-03T15:52:31.123+10"   len:  8  dump:  10001101|11110010|10001011|00001101|11100100|00101100|11011001|01011111
d"2017-05-03T15:52:03Z"         len:  5  dump:  10001101|11101101|10100110|10110101|01110010
d"2017-05-03T15:52:03.000-0130" len:  7  dump:  10001101|11110001|10000010|11010011|00110000|10001000|00010101
d"2017-05-03T15:52:03.923+00"   len:  7  dump:  10001101|11110001|10010110|00010011|00110100|10111110|10110100
```
##### List
```
+------------+-----+------------+------+
| RpcValue_1 | ... | RpcValue_n | TERM |
+------------+-----+------------+------+
example:
["a",123,true,[1,2,3],null]
10001100|10001010|00000001|01100001|10000110|01000000|01111011|10000011|10001100|01000001|01000010|01000011|11111111|10000100|11111111
```
##### Map
```
+------------+------------+-----+------------+------------+------+
| Blob key_1 | RpcValue_1 | ... | Blob key_n | RpcValue_n | TERM |
+------------+------------+-----+------------+------------+------+
example:
{"bar":2,"baz":3,"foo":1}
10001101|00000011|01100010|01100001|01110010|01000010|00000011|01100010|01100001|01111010|01000011|00000011|01100110|01101111|01101111|01000001|11111111
{"bar":2,"baz":3,"foo":[11,12,13]}
10001101|00000011|01100010|01100001|01110010|01000010|00000011|01100010|01100001|01111010|01000011|00000011|01100110|01101111|01101111|10001100|01001011|01001100|01001101|11111111|11111111
```
##### IMap
```
+------------+------------+-----+------------+------------+------+
| UInt key_1 | RpcValue_1 | ... | UInt key_n | RpcValue_n | TERM |
+------------+------------+-----+------------+------------+------+
example:
i{1:"foo",2:"bar",333:15}
10001110|00000001|10001010|00000011|01100110|01101111|01101111|00000010|10001010|00000011|01100010|01100001|01110010|10000001|01001101|01001111|11111111
```
##### MetaIMap
like IMap, but used for meta data storage with `UInt` keys with own `NameSpaceId` if specified.

##### MetaSMap
like Map, but used for meta data storage with `String` keyswith own `NameSpaceName` if specified.

Arbitrary mix of `MetaIMap` and `MetaSMap` can be prepended to `PackedValue`

### RpcValue with MetaData
MetaData are prepend before packed RpcValue in form of dictionary quoted by `<` and `>`. MetaMap may contain UInt and String keys.

example:
```
<1:2, 2:1, 8:"foo", 9:[1,2,3]>[17,18,19]
10000000|00000010|10000001|00000001|10001111|00000001|00000010|00000010|01000001|00001000|10001010|00000011|01100110|01101111|01101111|00001001|10001100|01000001|01000010|01000011|11111111|11111111|10001100|01010001|01010010|01010011|11111111
<1:2, 2:1, "foo": "bar">"baz"
```
## RPC
ChainPack RPC is relaxed form of JSON RPC, for example `jsonrpc` key is not required

Each RPC message is coded as `IMap` with `MetaTypeNameSpaceId == 1 (ChainPackNS)` and `MetaTypeId == 1 (ChainPackRpcMessage)`. Meta types are defined in `metatypes.h`

RequestId and RpcCallType are transmitted in message metadata. This allows us to get this information without parsing whole message. Broker can route messages according to this information without inspecting their content.

Defined ChainPack meta keys (`metatypes.h`):
```c++
struct Tag { enum Enum {Invalid = -1, MetaTypeId = 1, MetaTypeNameSpaceId, USER = 8 }; };
```
Defined ChainPackRpc message keys (`rpcmessage.h`):
```c++
struct Tag { enum Enum {RequestId = 8, Destination = 9, Method = 10};};
struct Key { enum Enum {Params = 1, Result, Error, ErrorCode, ErrorMessage, MAX};};
```
example:
```
RpcRequest Id=123, method="foo", params = {"a": 45, "b":  "bar", "c": [1,2,3]}
<8:123, 10:"foo">i{1:{"a":45,"b":"bar","c":[1,2,3]}}:  10000001|00000001|10001111|00000011|00000001|10000110|01111011|00000010|10001011|00000011|01100110|01101111|01101111|00000011|10001110|00000011|00000001|01100001|01101101|00000001|01100010|10001011|00000011|01100010|01100001|01110010|00000001|01100011|10001101|00000011|01000001|01000010|01000011

RpcResponse Id=123, result=42
<8:123>i{2:42u}:  10000001|00000001|10001111|00000010|00000001|10000110|01111011|00000100|00101010

```

#### Examples
JSON `{"compact":true,"schema":0}` 27 bytes

MessagePack 18 bytes

ChainPack `|Map|2|7|'c'|'o'|'m'|'p'|'a'|'c'|'t'|True|6|'s'|'c'|'h'|'e'|'m'|'a'|TinyUInt(0)|` 19 bytes

## CPON ChainPack Object Notation
Superset of JSON, same as JSON for types Map, List, String, int, double

**CPON extensions:**

* String - C-escaped Utf8 encoded string, can contain any char except of `"`, `\`, `TAB`, `CR`, `LF`, `0`. Supported escape sequences are `\0`, `\b`, `\r`, `\n`, `\t`. Octal, hexadecimal and unicode `\xHH` and `\uHHHH` sequences are not supported yet.
* MetaMap - arbitrary number of `< key: val , ...  >` meta maps, with UInt or String keys, kyes cannot be intermixed, example `<3:42, 4:"abc">`<"foo":2, "bar":"baz">``
* IMap - `i{ .... }`, example `i{3:42u, 4:"abc"}`
* Array - `aN[ .... ]`, where N is array size. Example `a5[1,2,3,4,5]`, type of array is type of first element, all the elements should be of the same type, check is made by parser. Array size can be deduced by parser, but we need to know this at the beginning if we want to convert Cpon array to ChainPack without memory allocation, see ccp2cp.
* UInt - u suffix, example `123u` is `UInt(123)`
* Decimal - n suffix, example `123.45n` is `Decimal(12345, 2)`
* Blob - x prefix, example `x"<HEX coded data>"` is `Blob(<HEX coded data>)`
* DateTime - d prefix, example `d"2017-05-03T15:52:31.123"`
 

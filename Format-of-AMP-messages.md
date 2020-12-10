# Format of AMP messages

AMP means Abstract Message Protocol. The following page provide information about the format of messages.

## Protocol

AMP is a very simple protocol. Each message contains a single header byte with protocol version and amount of data in the message, followed by length and data pairs.

```
      0        1 2 3 4     <length>    ...
+------------+----------+------------+
| <ver/argc> | <length> | <data>     | additional arguments
+------------+----------+------------+
```

### Header

The header of the message contains:
- Protocol version on the 4 upper bits;
- Amount of data in the message on the 4 lower bits. Thus, the amount of data is limited to 15 fields.

Protocol version is currently 1.

### Data

Each field of data is starting with a 32-bits integer `length` field Most Significant Byte first (MSB) wich correspond to the length of the following data.

Several types of data are defined:
- Blob buffer, just transmitted as-is;
- Bigint, a signed integer on 64-bits preceded by "b:". The `length` field is 8-bytes + 2;
- String, preceded by "s:". The `length` field is the size of the string + 2;
- JSON object, stringified string preceded by "j:". The `length` field is the size of the string + 2.

Important note: bigint is not tested and we don't know if the endianness should be LSB or MSB.

No separator is used between length/data pairs. There is virtually no limit to the size of the message.

`encoder` and `decoder` examples provide a nice demonstration of the frame format.
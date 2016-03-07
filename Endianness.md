Generated P4 packet processing pipeline uses big-endianness or host byte-order. Network facing modules, such as MAC or Avalon/AXI use little-endianness or network byte-order.

### Big Endianness
* memory
* `struct EtherData`

### Little Endianness
* 10G Mac
* `struct PacketData`
* Avalon Streaming
* AXI Streaming

### Endianness conversion
* `writePacketData()`
* `combine()`
* `split()`

### Example
* `writePacketData(Vector#(2, Bit#(64) data))`
* `01020304 05060708 090a0b0c 0d0e0f10 11121314 15161718 19202122 23242526`

    test
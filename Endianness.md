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
* `lpcap`                 `data[1]=0045000806050403 data[0]=0201161514131211`
* `writePacketData`
++

* 
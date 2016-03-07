Unfortunately, we have both big and little-endianness in pipeline. 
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
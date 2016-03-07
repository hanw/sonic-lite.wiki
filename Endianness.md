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
* Flow from host to Tx:
    * `lpcap` : read packet from pcap file
    * `data[1]=0045000806050403 data[0]=0201161514131211`
    * `writePacketData` convert data to host-order in packet buffer
    * `reverse(data) = 11121314151601020304050608004500`
    * reversed data is stored in `EtherData` in host order.
    * `writeData` in `PacketBuffer.bsv` stores host-ordered bytes to `memBuffer`

* Flow from Rx to Tx:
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
    * `lpcap` : read packet from pcap file `data[1]=0045000806050403 data[0]=0201161514131211`
    * `writePacketData` : convert data to host-order in packet buffer `reverse(data) = 11121314151601020304050608004500`
    * reversed data is stored in `EtherData` in host order.
    * `writeData` : takes `EtherData` and stores to `memBuffer` in `PacketBuffer.bsv`

* Flow from Rx to Tx:
    * `MacToRing` : Takes 2 beats of Bit#(64) in network order
    * `combine(vec(v0, v1))`
        * `EtherData.data = {v1, v0}`
        * `EtherData.mask = {v1.mask, v0.mask}`
    * `RingToMac` : Take one beat of Bit#(128), generate two beats of Bit#(64) in network order.
        * `PacketData[0].data = data[63:0]`
        * `PacketData[1].data = data[127:64]`
        * `PacketData[0].mask = mask[7:0]`
        * `PacketData[1].mask = mask[15:8]`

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
    * `MacToRing` : Takes 2 beats of Bit#(64) in network order, generate one beat of Bit#(128) in host order.
    * `combine(vec(v0, v1))`
        * `EtherData.data = {reverse(v1), reverse(v0)}`
        * `EtherData.mask = {reverseBits(v1.mask), reverseBits(v0.mask)}`
    * `RingToMac` : Take one beat of Bit#(128), generate two beats of Bit#(64) in network order.
        * `PacketData[0].data = reverse(data[63:0])`
        * `PacketData[1].data = reverse(data[127:64])`
        * `PacketData[0].mask = reverseBits(mask[7:0])`
        * `PacketData[1].mask = reverseBits(mask[15:8]) `


* Captured from Nic:
    * `0201161514131211 0045000806050403`, where it should be `1112131415160102 0304050608004500`
## Packet Memory

Packet are stored in [SharedBuffers](https://github.com/hanw/sonic-lite/blob/master/p4/bsv/SharedBuff.bsv). SharedBuffer provides a MemServerRequest data port, and two control ports (malloc and free) for allocating and deallocating memory cells. 

SharedBuffer consists of four sub-components: [Malloc](https://github.com/hanw/sonic-lite/blob/master/p4/bsv/Malloc.bsv), [MMU](https://github.com/hanw/sonic-lite/blob/master/p4/bsv/SharedBuffMMU.bsv), [MemServer](https://github.com/hanw/connectal/blob/master/bsv/MemServer.bsv) and actual memory instantiated using BRAM(memBuff).

Upon malloc, SharedBuff issues a request to MMU to get a new object identifier (id). The identifier is used to identify a packet stored in memory. When free-ing a packet, the id is returned to MMU to be reused. 

### Malloc
All available pages indices are stored in a FIFO `free_list` at initialization. The list size is kept by counter `pageAvail`. 

Upon allocating memory, if `free_list` has enough pages to handle the request, the exact number of requested pages are dequeued from `free_list` and enqueued to `page_fifo` for return. Free page counter `pageAvail` are decremented accordingly.

Upon freeing memory, the indices of free pages are enqueued back to `free_list`.

Control Ports:
* `init_mem()`: clear free list
* `alloc_mem(Bit#(PacketAddrLen) n)`: allocate `n` bytes of memory.
* `free_mem(Bit#(PageIdx) v)`: free page with idx `v`.

Data Ports:
* `pageAllocated`: type `PipeOut`, return allocated page indices.
* `regionAllocated`: type `PipeOut`, return region from which the page is from.
* `mmuIndication`: return allocated packet identifier.

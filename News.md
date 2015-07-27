This news page will be updated at probably irregular intervals as progress is made on various apps and so on in the repository

## 27th July 2015

Progress over the last couple of days: packets are now in the host, and integration with libpcap is underway. There are still a couple of issues on the packet data side - endianness of data transfers for the packet contents is to be sorted out (probably need swapping both to and from the host in PCIe DMA transfers); the sequence numbers are not correct as yet in the host; the receive packet lengths and timestamps need to be added; all the packet metadata is skipped to the host too, which seems to be a waste.

For the libpcap the plan is to use the shared memory access in pktgencap and have new libpcap data acquisition code that will use the shared memory access. This will be set up so that when the NFP code supports multiple packet capture streams (using either microc or picoengine code to determine which stream an incoming packet belongs to) then individual pcap instances will have access to individual streams.

The NFP code repo needs to be reworked to include this shared memory packet data stream delivery with an API, which the PCAP code can utilize. There also needs to be a test mechanism where the shared memory packet data stream can be filled from a test harness rather than from the NFP; this will enable more unit testing. This is the work going on at present.

The libpcap build will be done using the fork of the libpcap github repo that is in the nfp-example github space. If the NFP code proves to be valuable, then the patches for the libpcap repo may be upstreamed into the definitive libpcap repository, much like the Endace DAG code has been. Therefore the modifications in the libpcap repository in nfp-example have to be made with upstreaming in mind.

## 24th July 2015

There has not been much added in the last month with various other activities getting in the way of accessing the NFP cards. However, the next couple of weeks should see more forward progress.

The immediate goal is to get the packet generation and capture code up and running on linux systems, with the ability to generate and capture at 40Gbps at minimum Ethernet packet size. The generation side seems to be operational, but does not have the correct packet content as yet (currently it is probably byte-swapped), nor are there any special scripts for modifying packets. The capture side needs debugging in the firmware, as well as the ability on the host to write a set of captured packets out to a PCAP file.

To progress, the next step is to upgrade from simple hugepages to using SHM on top of hugepages, for the memory allocation shared with the NFP. This permits multiple linux processes to have access to the NFP data, and hence a set of capture processes can operate simultaneously (with the generator controller in a separate process too). This may well be critical to handle the packet rates required (the expectation is that a single x86 core can handle about one to two million packets per second, possibly up to five in pure capture - a long way short of 60Mpps of 40GbE).
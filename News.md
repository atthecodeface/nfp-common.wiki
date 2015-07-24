This news page will be updated at probably irregular intervals as progress is made on various apps and so on in the repository

## July 2015

There has not been much added in the last month with various other activities getting in the way of accessing the NFP cards. However, the next couple of weeks should see more forward progress.

The immediate goal is to get the packet generation and capture code up and running on linux systems, with the ability to generate and capture at 40Gbps at minimum Ethernet packet size. The generation side seems to be operational, but does not have the correct packet content as yet (currently it is probably byte-swapped), nor are there any special scripts for modifying packets. The capture side needs debugging in the firmware, as well as the ability on the host to write a set of captured packets out to a PCAP file.

To progress, the next step is to upgrade from simple hugepages to using SHM on top of hugepages, for the memory allocation shared with the NFP. This permits multiple linux processes to have access to the NFP data, and hence a set of capture processes can operate simultaneously (with the generator controller in a separate process too). This may well be critical to handle the packet rates required (the expectation is that a single x86 core can handle about one to two million packets per second, possibly up to five in pure capture - a long way short of 60Mpps of 40GbE).
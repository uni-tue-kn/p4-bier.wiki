The P4-Implementation covers Ethernet, IP, IGMP, BIER, and BIER-FRR and lies within the `P4-Implementation` folder.

## Structure

The implementation is structured as follows.

The `utils` directory contains the build scripts based on [p4lang/tutorials](https://github.com/p4lang/tutorials) for automatic topology generation and switch setup, which is slightly adjusted.

The `src/components` directory contains all the P4 code, including the standard pipeline files for the V1Switch.
The subdirectory `controls` contains the specialized control units, e.g. Bier, Ipv4, Mac and so on.

The `examples` folder contains example toplogies.

The `host_scripts` folder contains scripts used for sending and receiving packets on the host as well as the script that triggers the topology packets for the hosts.

The `host_cli` folder contains the implementation of the host cli for simpler usage.
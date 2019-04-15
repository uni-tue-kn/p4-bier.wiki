The P4-Implementation covers Ethernet, IP, IGMP, BIER, and BIER-FRR and lies within the `P4-Implementation` folder.

## Control blocks

### Port control block

The Port control block, defined in `src/components/controls/Port.p4` handles the initialization of the port information.

```
control Port(inout headers hdr,
                inout metadata meta,
                inout standard_metadata_t standard_metadata) {


action set_port_status(bit<8> livePorts) {
    meta.ports.status = livePorts;
    meta.ports.mdValid = 1;
}

table port_status {
    actions = {
        set_port_status;
    }
}

apply {
    if(meta.ports.mdValid == 0) {
        port_status.apply();
    }
}

}
```

The control block consists of a single table that stores the current available ports in a bitstring. When the port meta data is not valid, the port status gets initialized and written to the metadata.
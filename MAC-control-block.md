The mac control block, defined in `src/components/controls/Mac.p4`, takes care of layer 2 address customization. It rewrites the source and destination address on layer 2 according to the outgoing port.

## Mac apply

The entry point is the apply block of the control block and simply applies the `adjust_mac` table.

```
apply {
	adjust_mac.apply();
}
```

### Adjust mac table (adjust_mac)

The `adjust_mac` table is implemented as follows:

```
table adjust_mac {
	key = {
		standard_metadata.egress_port: exact;
	}
	actions = {
		set_mac;
	}
}
```

A table entry is matched against the outgoing port (`standard_metadata.egress_port`) and invokes the `set_mac` action that simply rewrites the layer 2 addresses.

```
action set_mac(macAddr_t srcAddr, macAddr_t dstAddr) {
	hdr.ethernet.srcAddr = srcAddr;
	hdr.ethernet.dstAddr = dstAddr;
}
```

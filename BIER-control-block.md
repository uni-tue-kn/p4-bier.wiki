The BIER control unit, defined in `src/components/controls/Bier.p4`, handles all (plain) bier packets.

## BIER Apply

The entry point is the apply block of the control unit:

```
apply {
    // set current meta data
    if(meta.bier_md.mdValid == 0) {
	set_meta_data();
    }

    // its a cloned packet and needs to be sliced
    if(standard_metadata.instance_type == PKT_INSTANCE_TYPE_INGRESS_CLONE) {
        // only recirculate when bit string is not empty
        if(meta.bier_md.remainingBits != 0) {
            recirculate<metadata>(meta);
        }

    } // otherwise do normal bift matching
    else {
        bift.apply();  // so apply normal bift
    }
}
```

If a bier packet arrives and the meta data is not yet initialized (or has been invalidated) the meta data gets inizialized. 

```
action set_meta_data() {
    meta.bier_md.remainingBits = hdr.bier.BitString;
    meta.bier_md.mdValid = 1;
}
```

Because it's a new bier packet, the `meta.bier_md.remainingBits` are set to the current BitString in the BIER header.

For a new bier packet the bift (bit index forwarding table) gets matched against the bitstring. If an entry is found, the egress port gets specified and the forwarding bit mask gets removed from the `meta.bier_md.remainingBits`. Afterwards the packet gets cloned and will be recirculated to invoke a new bier packet with the original bitstring except the already handled bits. 

If it's a cloned packet, indicated by the `standard_metadata.instance_type`, the clone flag gets removed and the packet gets recirculated, as long as there are bits left in `meta.bier_md.remainingBits`.


## Bit index forwarding table (BIFT)

The bit index forwarding table (BIFT) represents the main logic in the BIER control unit. The bift is implemented as follows:

```
table bift {
    key = {
        meta.bier_md.remainingBits: ternary;
	meta.ports.status: ternary;
    }
    actions = {
        forward;
	forward_encap;
        decap;
    }
}
```

A bier packet gets matched against the bift based on the `meta.bier_md.remainingBits` and the `meta.ports.status` field. Both, remaining bits and port status are  ternary match fields, that means that it's a wildcard match.

A ternary match field is defined by a value and a mask, separated by &&&. The entry 0b101&&&0b111 means, that the value `c` only matches this entry if `c & 0b111` equals 0b101.

**Example**

`meta.bier_md.remainingBits` are defined as `0b1001` and the table entry (only for remainingBits) is defined as 0b1000&&&0b1100. This table entry only applies when `0b1001 & 0b1100 = 0b1000` which is the case.

When a match occurs, one of three depositted actions, i.e. `forward`, `forward_encap` or `decap` will be executed, depending on the table entry.

### BIFT forward action

The `forward` action represents the 'normal' BIER case and forwards a BIER packet to an appropriate connected BFR.

```
action forward(bierBitmask fbm, egressSpec_t port) {
    hdr.bier.BitString = hdr.bier.BitString & fbm; // keep only bits relevant for child
    standard_metadata.egress_spec = port; // set out port

    meta.bier_md.remainingBits = meta.bier_md.remainingBits & ~fbm;
    clone_meta(); // clone packet to egress and recirc for remaining bits in bitstring
}
```

A table entry for the `forward` action contains the forwarding bitmask (fbm) and the appropriate outgoing port. First, the bier header of the outgoing packet will be adjusted and set only to the bits relevant for the next BFR. Those bits correspond to the logical AND of the current bitstring and the forwarding bitmask.

The `meta.bier_md.remainingBits`, which represents the not yet served bits, gets ANDed with the negative fbm (because those bits are not yet handled). Afterwards the packet gets cloned. The original packet will be send out of the specified port with only the bits activated which are relevant for the next BFR. 

### BIFT Forward encapsulated action

The `forward_encap` action represents the BIER-FRR case. This means that a packet should have been send out of a port which is not up (see `meta.ports.status`).

```
action forward_encap(bierBitmask fbm, ip4Addr_t srcAddr, ip4Addr_t dstAddr) {
    add_ip_header(srcAddr, dstAddr);
    meta.bier_md.remainingBits = meta.bier_md.remainingBits & ~fbm; // remove fbm used on the failed link

    clone_meta(); // clone packet to egress and recirc for remaining bits in bitstring
    recirculate<metadata>(meta); // recirculate to do normal IPv4 (tunnel)
}
```

The corresponding table entry contains the forward bitmask and a source and destination address for the ip tunnel. First, the IP header gets added to the bier packet with the corresponding source and destination address using the `add_ip_header` action of the control block. Afterwards, the remainingBits are adjusted analogous to the normal forward case. The packet gets cloned to serve the `meta.bier_md.remainingBits` and recirculated to apply the IPv4 control unit.

The `clone_meta` action is a shortcut for `clone3<metadata>(CloneType.I2E, 1024, meta)`, where 1024 is the mirroring port. The clone action clones the ingress packet to the egress flow, that means that even by adding an IP header in the ingress flow, the cloned packet doesn't contain this IP header because it copies the original ingress packet. Thats why the cloned packet gets handled by the bier control unit and not by the IPv4 control unit.

The `add_ip_header` action is implemented as follows

```
action add_ip_header(ip4Addr_t srcAddr, ip4Addr_t dstAddr) {
	hdr.ipv4.setValid(); // set outer ipv4 header
	hdr.ipv4.protocol = TYPE_IP_BIER; // set proto field to IP in IP tunnel (IP | Bier | IP)
	hdr.ethernet.etherType = TYPE_IPV4;
	hdr.ipv4.srcAddr = srcAddr;  // set src and dst Adress
	hdr.ipv4.dstAddr = dstAddr;  // for ip tunnel
}
```

First, the outer IPv4 header gets activated. This outer header is normally deactivated for correct parsing, because otherwise the etherType would be IPv4 and the IPv4 control unit would apply. Afterwards the protocol is set to `TYPE_IP_BIER`, which means its an IP | BIER packet. The ethertype is adjusted and source and destination address are set.

### BIFT decap action

The `decap` action decapsulates an BIER packet, i.e. the corresponding BFR-id of the switch is set.

```
action decap(bierBitmask decapBit) {
    hdr.ethernet.etherType = hdr.bier.Proto;
    hdr.bier.setInvalid(); // remove bier header

    meta.bier_md.remainingBits = meta.bier_md.remainingBits & ~decapBit; 
    
    // activate ipv4 header
    hdr.ipv4.setValid();
    hdr.ipv4 = hdr.ipv4_inner; // copy original ipv4 header to outer header f
    hdr.ipv4_inner.setInvalid();

    clone_meta(); // thats the changed bier packet, without decap bit
    recirculate<metadata>(meta);  // thats the ipv4 mc packet
}
```

The `decap` action deactivates the BIER header and activates the IPv4 header. To that end, the inner IPv4 header is copied to the outer IPv4 header and the packet gets recirculated to process the (new) IPv4 header. The BIER packet gets additionally cloned to process the remaining bits in `meta.bier_md.remainingBits`. The cloned packet is the original BIER packet, because it's an I2E clone.
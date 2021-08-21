The MTU of an interface is the maximum size of an _ethernet payload_. So, eg, an interface with an MTU of 1500 can carry packets of (at least) 1518 bytes: a 14-byte ethernet header plus a 1500-byte payload plus a 4-byte checksum. The 1500 byte payload could be, eg, a UDPv4 packet consisting of a 20-byte IPv4 header, an 8-byte UDP header, and a 1472-byte UDP payload.

If that UDP payload is a VXLAN packet, then (per [RFC 7348](https://tools.ietf.org/html/rfc7348#section-5)) it consists of 8 bytes for the fixed VXLAN header, followed by 14 bytes for the inner ethernet header, followed by the inner ethernet payload. (There is no inner trailing checksum.) That means the MTU (largest inner ethernet payload) of the VXLAN tunnel is 1500-20-8-8-14=1450 bytes, ie 50 bytes less than the MTU of the parent interface. OTOH, if the VXLAN packet is being sent over IPv6 then the outer UDPv6 packet has a 40-byte IPv6 header (assuming no IPv6 options) leaving less room for the inner ethernet payload, so the inner MTU is 1430. (It doesn't matter whether the _inner_ packets are IPv4 or IPv6 because the MTU gives the size of the inner ethernet payload, not the inner TCP/UDP payload.)

For Geneve (per [draft-ietf-nvo3-geneve-16](https://tools.ietf.org/html/draft-ietf-nvo3-geneve-16#section-3)), there is also a fixed 8-byte header, but also possibly options. According to [ovn-architecture(7)](http://www.openvswitch.org/support/dist-docs/ovn-architecture.7.html), OVN uses a single additional 32-bit option for datapath information, so that's an extra 4 bytes of Geneve metadata describing the option, and 4 bytes of actual OVN datapath data. So the MTU for OVN-Kubernetes should be 58 less than the parent MTU.

So:
  - OpenShift SDN: base MTU minus 50
  - OVN Kubernetes: base MTU minus 58
  - IPv6 or IPv6-primary dual-stack: subtract another 20 bytes
  - IPv4-primary dual-stack: same as for IPv4, because we'll use the nodes' IPv4 IPs as the tunnel endpoints, so the IPv6-ness is irrelevant
  - IPsec: subtract another 46 bytes

If, in the future, we implement "namespace tagging" / "packet marking" / whatever in OVN Kubernetes, that will probably require another 8 bytes of Geneve options.
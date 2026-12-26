# Bridge topology

The `bridge` role manages only bridge topology: creation of the configured bridge profile and attachment of its physical interface. `bridge_enabled` disables these topology tasks; it does not change or remove existing NetworkManager profiles. Configure IP addresses and VLANs independently with the `network` role.

`bridge_interface` contains the NetworkManager bridge connection name, device name, and STP setting. `bridge_physical_interface` and `bridge_physical_connection_name` select the physical interface and its direct Ethernet profile. When bridge topology is enabled, the role disables autoconnect on the direct Ethernet profile and configures the physical interface as a bridge slave.

```yaml
bridge_enabled: true
bridge_physical_interface: ens4
bridge_physical_connection_name: Wired connection 1
bridge_interface:
  conn_name: bridge-br0
  ifname: br0
  stp: false
```

Enabling STP is useful to prevent Layer 2 loops, but it can delay forwarding while the bridge learns topology (up to the legacy STP forwarding delay, commonly around 30 seconds; RSTP converges faster when supported and configured end-to-end). It also adds BPDU/topology-change behavior and can cause unexpected blocking if another bridge becomes root; CPU overhead is normally negligible. Switch support alone does not guarantee RSTP negotiation, so ensure the bridge and switch use compatible modes. This role keeps STP explicitly configurable and leaves the existing `false` setting unchanged.

Applying topology changes can interrupt network access. Review interface names before applying remotely and keep an alternate access path available. The local tests use a recording NetworkManager module; they do not contact or change the configured host.
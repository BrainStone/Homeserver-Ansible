# Network configuration

The `network` role manages a NetworkManager parent profile's IP settings and VLAN profiles independently of bridge creation. `network_vlan_parent` selects the device for parent IP configuration and VLAN attachment; the role discovers its active NetworkManager profile and supports bridge and Ethernet profiles. No profile name, connection type, or interface name is configurable through `network_interface`, which contains only IP settings. For bridge profiles, the role reads and preserves the existing STP setting when updating IP configuration. The selected device must have an active NetworkManager profile.

IPv4 is configured per connection with `ipv4.method: static` or `ipv4.method: dhcp`. Static connections accept `addresses`, optional `gateway`, and `dns`; omit `gateway` when no static gateway is wanted. DHCP obtains its network settings from NetworkManager. The role does not run extra commands to clear a gateway already saved on an existing profile, or to remove a saved IPv6 token when `ipv6_suffix` is unset; clean up such old values explicitly if needed. IPv6 addressing is always automatic. Set an optional `ipv6_suffix` such as `"::42"` in `network_interface` or a VLAN entry to configure the NetworkManager token and use `eui64`; the configured suffix is the source of truth and is never inferred from an assigned address. A suffix selects `prefer-public-addr`; without one, the role selects `stable-privacy` address generation and `prefer-temp-addr`. Token and address-generation settings use `community.general.nmcli` options introduced in version 14.1.0, so install `community.general` 14.1.0 or newer. `route_metric` is optional per connection; when provided, the same value is assigned to IPv4 and IPv6.

```yaml
network_interface:
  ipv4:
    method: static
    addresses:
      - 192.0.2.10/24
    gateway: 192.0.2.1
    dns:
      - 192.0.2.53
  ipv6_suffix: "::42"
  route_metric: 50
network_vlan_parent: br0
network_vlans:
  - id: 101
    label: ISP 1
    ipv4:
      method: dhcp
    route_metric: 75
```

VLAN device names are generated as `vlan<ID>` and connection names as `vlan<ID>` or `vlan<ID> (<label>)`. To configure a standalone Ethernet interface and VLANs without bridge topology, set `network_vlan_parent` to the Ethernet device; run only the `network` tag if no bridge topology changes are wanted. Changing the VLAN parent changes both the parent receiving IP settings and the VLAN attachment, but does not change the VLAN IP settings. This role does not delete old profiles during migration.

Activating profiles can interrupt network access. Review interface names, VLAN parent, and IP settings before applying remotely, and keep an alternate access path available. The local tests use a recording module and fake `nmcli`; they do not contact or change the configured host.
# Router configuration

## Router ID (`id`)

`id` refers to the ID (IPv4 address format) used by several processes like *OSPF* and *BGP*. Expects an **IPv4 address**.

Example:

```yaml
id: "123.145.167.189"
```

> [!NOTE]
> This field isn't required, but a router must have an ID, which is why if you don't set one, it will be generated for you. If no `id` is specified, it falls back to the IPv4 loopback. If none was specified or assigned, a unique ID is generated based on the router's name.

## Vendor (`brand`)

`brand` is the vendor of the router.

Valid options are:
* `Cisco` for Cisco IOS 15.2 (*default*)

## Loopback addresses (`loopback_v4` and `loopback_v6`)

`loopback_v4` and `loopback_v6` are overrides for the automatically generated **IPV4 and IPv6 loopback addresses**, and expect **IPv4 and IPv6 addresses** respectively. To know when loopback addresses are generated, see the AS documentation on [IP versions](https://github.com/Tuasco/router-quack/wiki/Documentation_YAML_AS#ip-versions-networks) and [Loopback spaces](https://github.com/Tuasco/router-quack/wiki/Documentation_YAML_AS#loopback-spaces-loopback_space_v4-and-loopback_space_v6).

Example:

```yaml
loopback_v4: "10.1.1.1"
loopback_v6: "2001:1:1:1::1"
```

## Ownership (`external`)

When `external` is set to true, the generation of the router's configuration is **skipped**. It is only there to help generate correct configurations for the routers it connects to. The default value is `false`.

Example:

```yaml
external: true
```

> [!WARNING]
> The interfaces of external routers must have manually defined valid link addresses for all of their interfaces. See the interface documentation on [IP and link addresses](https://example.org).

## Configuring BGP (`bgp`)

`bgp` is an optional field that allows you to define both `ibgp` (a boolean) and `networks` (a list).

`ibgp` sets whether the router should set an **iBGP sessions** with other routers in the same AS. By default, true if the [IGP](Documentation_YAML_AS#internal-gateway-protocol-igp) is *iBGP* or if the router is on the edge without being VPN customer, else false.

`policies` determines whether BGP policies should be applied. Enabled by default on Edge routers that aren't VPN customers.

`networks` sets a list of **advertised networks**. IPv4 and IPv6 networks go into their respective address family configuration.

Example:

```yaml
bgp:
  ibgp: true
  networks:
    - "8.8.8.8/32"
```

## Configuring VRFs (`vrfs`)

`vrfs` takes the name of VRFs used in the router. Example:

```yaml
vrfs:
  CUSTOMER_A: { }
  CUSTOMER_B: { }
```

Additionally, each VRF takes parameters that are otherwise automatically assigned:

```yaml
CUSTOMER_A:
  route_distinguisher: "111:1"
  override_as: false # Whether to override the BGP route's AS (default is true)
  import_targets: [ 111:10 ]
  export_targets: [ 111:10, 111:20 ]
```

## Additional custom configuration (`additional_config`)

`additional_config` allows you to write your own **router configuration**, which will be simply appended to the generated router configuration files. The configuration written here isn't checked and might clash with the generated configuration. No syntax check is performed neither. A warning is thrown if this feature is used.

Example:

```yaml
additional_config: |
  ip http server
  ip http secure-server
```

## Defining interfaces (`interfaces`)

`interfaces` take a dictionary of the interfaces of the router.

Example:

```yaml
interfaces:
  GigabitEthernet1/0:
    ...
  GigabitEthernet2/0:
    ...
```

To see how to define interfaces, check out the documentation of [interface configuration](https://github.com/Tuasco/router-quack/wiki/Documentation_YAML_Interface) in YAML.

> [!IMPORTANT]
> Interfaces' names must be unique. router-quack doesn't check their validity with the router.

## Global settings

Some settings are no intrinsic to AS, rather to routers, yet they are defined at the AS level to be applied to all routers by default (hence the 'global'). Naturally, they can be overridden in each router.

These settings are:
* [MTU (`mtu`)](Documentation_YAML_Interface#mtu-mtu)

---

<p align="center">
  <a href="Documentation_YAML_TOC">📖 Back to Summary</a>
  &nbsp; 🦆  &nbsp;
  <a href="Documentation_YAML_Interface">Next: Interface configuration ▶️</a>
</p>
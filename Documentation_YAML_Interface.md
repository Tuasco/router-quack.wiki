# Interface configuration

Before jumping in, let's define what a **link** is.

A link is a matching pair of IP addresses **between two interfaces**, allowing them to talk on level 3 and more. A matching pair of IP addresses are two IP addresses (IPv4 or IPv6) that belong to the **same network while being different**.

## Neighbour router (`neighbour`)

`neighbour` is the name of the neighbour router. If the neighbour is in a different AS, it must be **prepended with its AS number**, separated by ':' (i.e. `112:R1`).

Example:

```yaml
neighbour: "R2"
```

`neighbour` also accepts more explicit values. This is particularly useful (and really, the only valid form) when the **routers' names are integers**:
```yaml
# Long form
neighbour:
  as: 111
  router: "R1"
  interface: "GigabitEthernet1/0"

# Short form
neighbour: { as: 111, router: "R1", interface: "GigabitEthernet1/0" }
```

Parallel links are also supported. However, when many interfaces reference the same router, it is unclear to each interface which one exactly from the referenced router is its neighbour. In this case, you must explicitly specify the neighbour interface:

```yaml
R1:
  interfaces:
    GigabitEthernet1/0:
      neighbour: "R2:GigabitEthernet1/0"
    GigabitEthernet2/0:
      neighbour: "R2:GigabitEthernet2/0"
R2:
  interfaces:
    GigabitEthernet1/0:
      neighbour: "R1:GigabitEthernet1/0"
    GigabitEthernet2/0:
      neighbour: "R1:GigabitEthernet2/0"
```

> [!TIP]
> The same configuration can be minimally expressed:
> ```yaml
> R1:
>   interfaces:
>     GigabitEthernet1/0:
>       neighbour: "R2:GigabitEthernet1/0" # Only specify this neighbour explicitly
>     GigabitEthernet2/0:
>       neighbour: "R2"
> R2:
>   interfaces:
>     GigabitEthernet1/0:
>       neighbour: "R1" # This doesn't need to be explicit because its neighbour is
>     GigabitEthernet2/0:
>       neighbour: "R1"
> ```
> The other two interfaces - `GigabitEthernet2/0` of both routers - are the only implicit interfaces left: they can safely be implicit.

> [!IMPORTANT]
> When connecting to an **external router**, [IP link addresses](#ip-and-link-addresses-addresses) are expected. If the router is **in a different AS**, a warning will be thrown if no IP link addresses are found.

## BGP relationship (`bgp`)

`bgp` refers to the eBGP relationship between two routers.

Valid options are:
* `none` for no eBGP session (*default*)
* `client` for setting a router as a client
* `peer` for setting a router as a peer
* `provider` for setting a router as a provider

> [!TIP]
> When defining an inter-AS link, you almost always want to define a BGP relationship (other than `none`). When defining and intra-AS link, you almost always want no eBGP session

> [!IMPORTANT]
> BGP relationships must match. For instance, when set to `none`, it must also be set to `none` on the neighbour's interface.
>
> Other matching pairs include:
> * `client` and `provider`
> * `peer` and `peer`

## VRF (`vrf`)

When assigning a VRF to an interface, you must make sure the VRF is declared [at the router's level](Documentation_YAML_Router#configuring-vrfs-vrfs) ([or the AS's](Documentation_YAML_AS#global-settings)). Then, you use the same name in the interface:

```yaml
vrf: "CUSTOMER_A"
```

> [!IMPORTANT]
> Because of BGP route filtering, setting other bgp relationships than `provider` on the CE and `client` on the PE won't work.

## IP and link addresses (`addresses`)

`addresses` expects a list of **IP addresses in CIDR notation**. If one IP addresses happens to match one defined in the neighbour's interface, it is interpreted as a **link**. Other `addresses` items are treated as extra addresses on the interface.

Example:

```yaml
addresses:
  - "192.168.1.0/31"
  - "2001:1:1:1::12/128"
```

> [!IMPORTANT]
> Interfaces can only have one IPv4 address. If you set `networks` to `ipv4` or `both` (see the AS documentation on [IP versions](Documentation_YAML_AS#ip-versions-networks)) and provide a manual IPv4 address, it must match the neighbour's interface to form a link address.

## MTU (`mtu`)

You can specify a custom MTU on any interface. If you change the MTU on two linked interfaces, they must match values. By default, this value is set to the neighbour's MTU, or 1524 in case of MPLS with `LDP`, or 1500.

Example:

```yaml
mtu: 9000
```

## Additional custom configuration (`additional_config`)

`additional_config` allows you to write your own **interface configuration**, which will be simply appended to the generated interface configuration files. The configuration written here isn't checked and might clash with the generated configuration. No syntax check is performed neither. A warning is thrown if this feature is used.

Example:

```yaml
additional_config: |
  ip redirects
  ipv6 redirects
```

---

<p align="center">
  <a href="Documentation_YAML_TOC">📖 Back to Summary</a>
</p>
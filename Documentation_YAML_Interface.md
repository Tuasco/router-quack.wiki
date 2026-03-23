# Interface configuration

Before jumping in, let's define what a **link** is.

A link is a matching pair of IP addresses **between two interfaces**, allowing them to talk on level 3 and more. A matching pair of IP addresses are two IP addresses (IPv4 or IPv6) that belong to the **same network while being different**.

## Neighbour router (`neighbour`)

`neighbour` is the name of the neighbour router. If the neighbour is in a different AS, it must be **prepended with its AS number**, separated by ':' (i.e. `112:R1`).

Example:

```yaml
neighbour: "R2"
```

> [!CAUTION]
> Currently, router-quack doesn't support parallel links (connecting two routers with more than one link) when the router's name is an `integer`, though we're working on it. See [#27](https://github.com/Tuasco/router-quack/issues/27).

## BGP relationship (`bgp`)

`bgp` refers to the eBGP relationship between two routers.

Valid options are:
* `none` for no eBGP session (*default*)
* `client` for setting a router as a client
* `peer` for setting a router as a peer
* `provider` for setting a router as a provider

> [!IMPORTANT]
> BGP relationships must match. For instance, when set to `none`, it must also be set to `none` on the neighbour's interface.
>
> Other matching pairs include:
> * `client` and `provider`
> * `peer` and `peer`

> [!TIP]
> When defining an inter-AS link, you almost always want to define a BGP relationship (other than `none`). When defining and intra-AS link, you almost always want no eBGP session

> [!CAUTION]
> Currently, router-quack doesn't support actual BGP strategies, meaning free meals will be distributed 🍔. For more information, see [#18](https://github.com/Tuasco/router-quack/issues/18).

## IP and link addresses (`addresses`)

`addresses` expects a list of **IP addresses in CIDR notation**. If one IP addresses happens to match one defined in the neighbour's interface, it is interpreted as a **link**. Other `addresses` items are treated as extra addresses on the interface.

Example:

```yaml
addresses:
  - "192.168.1.0/31"
  - "2001:1:1:1::12/128"
```

> [!WARNING]
> Interfaces can only have one IPv4 address. If you set `networks` to `ipv4` or `both` (see the AS documentation on [IP versions](Documentation_YAML_AS#ip-versions-networks)) and provide a manual IPv4 address, it must match the neighbour's interface to form a link address.

---

<p align="center">
  <a href="Documentation_YAML_TOC">📖 Back to Summary</a>
</p>
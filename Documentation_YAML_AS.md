# AS configuration

## Internal Gateway Protocol (`igp`)

`igp` refers to the set of protocols used **intra-AS**.

Valid options are:
* `iBGP` for iBGP with OSPF (*default*)
* `OSPF` for OSPF only core

## IP versions (`networks`)

`networks` refers to the IP versions used by the routers of the AS. This impacts **loopback**, as well as **link** addresses. In turn, it impacts **address-families** used by BGP.

Valid options are:
* `IPv4, IPv6` for both IPv4 and IPv6 (*default*)
* `IPv4` for IPv4 only
* `IPv6` for IPv6 only

> [!WARNING]
> Once an address family is opted into, it becomes mandatory for all routers in the AS to have both a loopback and a link address of said family. This is achieved either by setting them [manually](https://github.com/Tuasco/router-quack/wiki/Documentation_YAML_Router), or by setting the corresponding [loopback](#loopback-spaces-loopback_space_v4-and-loopback_space_v6) and [networks](#networks-spaces-networks_space_v4-and-networks_space_v6) spaces.

## Loopback spaces (`loopback_space_v4` and `loopback_space_v6`)

`loopback_space_v4` and `loopback_space_v6` expect an **IPv4 network** and an **IPv6 network** respectively. These networks are then treated as a list of addresses, and attribute one to each router (one of each family).

Example:
```yaml
loopback_space_v4: "10.1.1.0/24"
loopback_space_v6: "2001:1:1:1::/64"
```

## Networks spaces (`networks_space_v4` and `networks_space_v6`)

`networks_space_v4` and `networks_space_v6` expect an **IPv4 network** and an **IPv6 network** respectively. These networks are then treated as a list of **/31** or **/127** networks, and attribute one to each link (one of each family).

Example:
```yaml
networks_space_v4: "10.2.2.0/24"
networks_space_v6: "2001:db8:1:1::/64"
```

## Defining routers (`routers`)

`routers` take a dictionary of the routers of the AS.

Example:
```yaml
routers:
  R1:
    ...
  R2:
    ...
```

To see how to define routers, check out the documentation of [router configuration](https://github.com/Tuasco/router-quack/wiki/Documentation_YAML_Router) in YAML.

> [!CAUTION]
> Currently, router names must be unique, even across ASs. For more information, see [#15](https://github.com/Tuasco/router-quack/issues/15)

## Global settings

Some settings are no intrinsic to AS, rather to routers, yet they are defined at the AS level to be applied to **all routers by default** (hence the 'global'). Naturally, they can be overridden in each router.

These settings are:
* [Vendor (`brand`)](https://github.com/Tuasco/router-quack/wiki/Documentation_YAML_Router#vendor-brand)
* [Ownership (`external`)](https://github.com/Tuasco/router-quack/wiki/Documentation_YAML_Router#ownership-external)

---

<p align="center">
  <a href="Documentation_YAML_TOC">📖 Back to Summary</a>
  &nbsp; 🦆  &nbsp;
  <a href="Documentation_YAML_Router">Next: Router configuration ▶️</a>
</p>

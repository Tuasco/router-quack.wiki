# AS configuration

## IP versions (`address_family`)

`address_family` refers to the IP versions used by the routers of the AS. This impacts **loopback**, as well as **link** addresses. In turn, it impacts **address-families** used by BGP and whether **6PE** and **6VPE** are configured.

Valid options are:
* `Both`, `Dual` or `IPv4, IPv6` for both IPv4 and IPv6 (*default*)
* `IPv4` for IPv4 only
* `IPv6` for IPv6 only

> [!TIP]
> In the case of an MPLS core, setting IPv6 only enables 6PE.

## Internal Gateway Protocol (`igp`)

`igp` refers to the set of protocols used **intra-AS**.

Valid options are:
* `OSPF` for OSPF only core
* `None` (*default*)

## Core Protocol (`core`)

`core` refers to the core's main **intra-AS** protocol.

Valid options are:
* `iBGP` for full-mesh iBGP
* `LDP` for an LDP core
* `None` (*default*)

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

## Deploy (`deploy`)

`deploy` sets one or multiple auto-deploy methods to run after the pipeline was successful and the configuration files have been successfully generated. Valid options are:

- ```yaml
  gns3: # For GNS3
    server: "http://localhost:3080"
    project: "Quack"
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

## Global settings

Some settings are no intrinsic to AS, rather to routers, yet they are defined at the AS level to be applied to **all routers by default** (hence the 'global'). Naturally, they can be overridden in each router.

These settings are:
* [Vendor (`brand`)](Documentation_YAML_Router#vendor-brand)
* [Ownership (`external`)](Documentation_YAML_Router#ownership-external)
* [Configuring VRFs (`vrfs`)](Documentation_YAML_Router#configuring-vrfs-vrfs)
* [MTU (`mtu`)](Documentation_YAML_Interface#mtu-mtu)

---

<p align="center">
  <a href="Documentation_YAML_TOC">📖 Back to Summary</a>
  &nbsp; 🦆  &nbsp;
  <a href="Documentation_YAML_Router">Next: Router configuration ▶️</a>
</p>

# Documentation

This aims to be a comprehensive user documentation of router-quack for the **YAML intent file format**.

## Summary

* [Introduction](Documentation_YAML_Intro)
  * [Why YAML?](Documentation_YAML_Intro#why-yaml)
  * [How to write YAML?](Documentation_YAML_Intro#how-to-write-yaml)
* [AS configuration](Documentation_YAML_AS)
  * [IP versions (`address_family`)](Documentation_YAML_AS#ip-versions-address_family)
  * [Internal Gateway Protocol (`igp`)](Documentation_YAML_AS#internal-gateway-protocol-igp)
  * [Core Protocol (`core`)](Documentation_YAML_AS#core-protocol-core)
  * [Loopback spaces (`loopback_space_v4` and `loopback_space_v6`)](Documentation_YAML_AS#loopback-spaces-loopback_space_v4-and-loopback_space_v6)
  * [Networks spaces (`networks_space_v4` and `networks_space_v6`)](Documentation_YAML_AS#networks-spaces-networks_space_v4-and-networks_space_v6)
  * [Defining routers (`routers`)](Documentation_YAML_AS#defining-routers-routers)
  * [Deploy (`deploy`)](Documentation_YAML_AS#deploy-deploy)
  * [Other default settings](Documentation_YAML_AS#global-settings)
* [Router configuration](Documentation_YAML_Router)
  * [Router ID (`id`)](Documentation_YAML_Router#router-id-id)
  * [Vendor (`brand`)](Documentation_YAML_Router#vendor-brand)
  * [Loopback addresses (`loopback_v4` and `loopback_v6`)](Documentation_YAML_Router#loopback-addresses-loopback_v4-and-loopback_v6)
  * [Ownership (`external`)](Documentation_YAML_Router#ownership-external)
  * [Configuring BGP (`bgp`)](Documentation_YAML_Router#configuring-bgp-bgp)
  * [Configuring VRFs (`vrfs`)](Documentation_YAML_Router#configuring-vrfs-vrfs)
  * [Additional custom configuration (`additional_config`)](Documentation_YAML_Router#additional-custom-configuration-additional_config)
  * [Defining interfaces (`interfaces`)](Documentation_YAML_Router#defining-interfaces-interfaces)
  * [Other default settings](Documentation_YAML_Router#global-settings)
* [Interface configuration](Documentation_YAML_Interface)
  * [Neighbour router (`neighbour`)](Documentation_YAML_Interface#neighbour-router-neighbour)
  * [BGP relationship (`bgp`)](Documentation_YAML_Interface#bgp-relationship-bgp)
  * [VRF (`vrf`)](Documentation_YAML_Interface#vrf-vrf)
  * [IP and link addresses (`addresses`)](Documentation_YAML_Interface#ip-and-link-addresses-addresses)
  * [MTU (`mtu`)](Documentation_YAML_Interface#mtu-mtu)
  * [Additional custom configuration (`additional_config`)](Documentation_YAML_Interface#additional-custom-configuration-additional_config)

---

<p align="center">
  <a href="Documentation_YAML_Intro">Next: Introduction ▶️</a>
</p>
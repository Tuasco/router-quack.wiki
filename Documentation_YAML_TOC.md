# Documentation

This aims to be a comprehensive user documentation of router-quack for the **YAML intent file format**.

## Summary

* [Introduction](https://github.com/Tuasco/router-quack/wiki/Documentation_YAML_Intro)
  * [Why YAML?](https://github.com/Tuasco/router-quack/wiki/Documentation_YAML_Intro#why-yaml)
  * [How to write YAML?](https://github.com/Tuasco/router-quack/wiki/Documentation_YAML_Intro#how-to-write-yaml)
* [AS configuration](https://github.com/Tuasco/router-quack/wiki/Documentation_YAML_AS)
  * [Internal Gateway Protocols (`igp`)](https://github.com/Tuasco/router-quack/wiki/Documentation_YAML_AS#internal-gateway-protocol-igp)
  * [IP versions (`networks`)](https://github.com/Tuasco/router-quack/wiki/Documentation_YAML_AS#ip-versions-networks)
  * [Loopback spaces (`loopback_space_v4` and `loopback_space_v6`)](https://github.com/Tuasco/router-quack/wiki/Documentation_YAML_AS#loopback-spaces-loopback_space_v4-and-loopback_space_v6)
  * [Networks spaces (`networks_space_v4` and `networks_space_v6`)](https://github.com/Tuasco/router-quack/wiki/Documentation_YAML_AS#networks-spaces-networks_space_v4-and-networks_space_v6)
  * [Defining routers (`routers`)](https://github.com/Tuasco/router-quack/wiki/Documentation_YAML_AS#defining-routers-routers)
  * [Other default settings](https://github.com/Tuasco/router-quack/wiki/Documentation_YAML_AS#global-settings)
* Router configuration
  * Router ID (`id`)
  * Vendor (`brand`)
  * Loopback addresses (`loopback_v4` and `loopback_v6`)
  * Ownership (`external`)
  * Defining interfaces (`interfaces`)
* Interface configuration
  * Neighbour router (`neighbour`)
  * BGP relationship (`bgp`)
  * IP addresses and link addresses (`addresses`)
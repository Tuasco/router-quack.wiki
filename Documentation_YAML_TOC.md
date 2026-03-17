# Documentation

This aims to be a comprehensive user documentation of router-quack for the **YAML intent file format**.

## Summary

* [Introduction](https://github.com/Tuasco/router-quack/wiki/Documentation_YAML_Intro)
  * [Why YAML?](https://github.com/Tuasco/router-quack/wiki/Documentation_YAML_Intro#why-yaml)
  * [How to write YAML?](https://github.com/Tuasco/router-quack/wiki/Documentation_YAML_Intro#how-to-write-yaml)
* AS configuration
  * Internal Gateway Protocols (`igp`)
  * IP versions (`networks`)
  * Loopback spaces (`loopback_space_v4` and `loopback_space_v6`)
  * Defining routers (`routers`)
  * Other default settings
    * Default vendor (`brand`)
    * Default ownership (`external`)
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
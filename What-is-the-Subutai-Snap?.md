The Subutai Snap is essentially the packaging for the Subutai P2P OS minus the [Management Container](https://github.com/subutai-blueprints/hackathon/wiki/What-is-a-Subutai-Peer%3F#management-container). It needed to create a Peer [Resource Host](https://github.com/subutai-blueprints/hackathon/wiki/What-is-a-Subutai-Peer%3F#resource-hosts). It contains the services needed to amalgamate resources from physical or virtual machines into a single [Subutai Peer](https://github.com/subutai-blueprints/hackathon/wiki/What-is-a-Subutai-Peer%3F).

Snappy or snapd as it is now called was used as the packaging for Subutai. Why? Well first of all it provides a sandbox for containers other people own and prevents them from escaping this sandbox. Secondly it is a transactional package manager. Peers cannot afford to be compromised due to an upgrade failure where they fail to upgrade yet enter an inconsistent state. 

See the [Subutai Snap Subproject Wiki](https://github.com/subutai-io/snap/wiki) for detailed information. 

<!--
PARENT_PATH: /FAQ
ORIGIN: github
-->


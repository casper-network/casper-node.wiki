Protocol version 2.2.0 upgrade will occur at Era 21742, around 2026-03-23 16:02 UTC.

Summary of changes in this upgrade: [[text](https://github.com/casper-network/casper-node/releases/tag/v2.2.0)](https://github.com/casper-network/casper-node/releases/tag/v2.2.0)

Staging the Upgrade

Run:

`sudo -u casper casper-node-util stage_protocols casper.conf`

Note: the latest version of casper-node-launcher installs casper-node-util this can also be installed with sudo apt install casper-node-util, without restarting the node. If you do not want to install, you can still use the deprecated /etc/casper/node_util.py with sudo -u casper /etc/casper/node_util.py stage_protocols casper.conf.

This should show 2_1_1 already staged and 2_2_0 now staging.

casper-node-util watch

Should show: `Next Upgrade: {'activation_point': 21742, 'protocol_version': '2.2.0'}`
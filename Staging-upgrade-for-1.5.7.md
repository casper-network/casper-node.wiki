## 1.5.7 Release
Patching of exploit and correct of global state data

This is an immediate upgrade and the network will resume one 67+% of validator stake are upgraded and running.

We am expecting that you node is recent and has a node_util.py. If this is not the case, contact for custom instructions.

Instructions to stage:

(Not required, but good for troubleshooting to have clean log history to start from.)

`sudo /etc/casper/node_util.py rotate_logs`

`sudo -u casper /etc/casper/node_util.py stage_protocols casper.conf`
`sudo /etc/casper/node_util.py force_run_version 1_5_7`


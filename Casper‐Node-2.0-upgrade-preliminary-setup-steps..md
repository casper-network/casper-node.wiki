# Server version

It is expected that all are running Ubuntu 20.04, 22.04, or 24.04. Versions newer than 20.04 require manual install of openssl1.1. Binaries for 2.0 casper-node and utilities are built on 20.04 version of libc and are not compatible with out of support 18.04.

This will install libssl 1.1 if on 22.04 or 24.04.
```bash
curl -f -JLO http://security.ubuntu.com/ubuntu/pool/main/o/openssl/libssl1.1_1.1.1f-1ubuntu2_amd64.deb
sudo apt install ./libssl1.1_1.1.1f-1ubuntu2_amd64.deb
```

If your node is running 20.04 or newer, it will be compatible with 2.0 casper-node upgrade.

# repo.casper.network

 The old `repo.casperlabs.io` debian repo has been shut down. There is no secure way to point to a new repo without manual steps.  
 
 Load [repo.casper.network](https://repo.casper.network) in your browser and follow the steps listed. These will setup your node to pull debian packages for 2.0 staging.

# New staging location

`/etc/casper/network_configs` stores `casper.conf` and `casper-test.conf`. Both of these config files need updated. This can be done by installing a new version of `casper-node-launcher` from the new debian repo added above. However, this will stop the node and start it again.  

No functional changes are needed for `casper-node-launcher` so this can also be down by just downloading the new files:

```bash
cd /etc/casper/network_configs
sudo -u casper curl -JLO https://genesis.casper.network/casper/casper.conf
sudo -u casper curl -JLO https://genesis.casper.network/casper/casper-test.conf
```

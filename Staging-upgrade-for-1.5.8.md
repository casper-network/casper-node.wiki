## 1.5.8 Release
This is an rapid update to include some regressions from Rust dependency libraries and auction configuration changes.

Activation will occur at Era: 14653

This should occur at approximately:
* US-Pacific 8/9/2024 6:41
* US-Eastern 8/9/2024 9:41
* UTC 8/9/2024 13:41
* CET 8/9/2024 14:41
* HK 8/9/2024 21:41

## Instructions to stage:

`sudo -u casper /etc/casper/node_util.py stage_protocols casper.conf`

## Late staging recovery

If you are staging this late, put a recent trusted_hash in the `/etc/casper/1_5_8/config.toml` to make sure you latch on.

If you are a validator, make sure you have not been evicted: https://docs.casper.network/operators/becoming-a-validator/recovering/

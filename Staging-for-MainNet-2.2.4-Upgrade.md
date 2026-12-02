Protocol version `2.2.4` upgrade will occur at Era `24862`, around 2026-12-08 13:31 UTC.

Summary of changes in this upgrade: TBA (security upgrade)

## Staging the Upgrade

- Run: `sudo -u casper casper-node-util stage_protocols casper.conf`

  This should show `2_2_2` already staged and `2_2_4` now staging.

- Run to confirm staging: `casper-node-util watch`

  This should show: `Next Upgrade: {{'activation_point': 24862, 'protocol_version': '2.2.4'}`


- Run to verify binary checksum: `sha256sum /var/lib/casper/bin/2_2_4/casper-node`

  This should show: `ba0be0b63159ef77aa13754832af40289899188bcb2b393ae72fc03fad25f224`
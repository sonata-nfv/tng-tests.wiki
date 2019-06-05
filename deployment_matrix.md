# Deployment matrix

| Environment                 | Openstack     | Kubernetes  | WIM (ODL)  | Comment                                     |
|-----------------------------|---------------|-------------|------------|---------------------------------------------|
| pre-int-sp-ath.5gtango.eu   | 10.100.32.200 | 10.200.16.2 | 10.30.0.13 |                                             |
| int-sp-ath.5gtango.eu       | 10.100.32.200 | 10.200.16.2 |            |                                             |
| sta-sp-ath.5gtango.eu       | 10.100.32.200 |             |            |                                             |
| sta-sp-ath-v4-0.5gtango.eu  | 10.100.32.200 |             |            |                                             |
| sta-sp-ath.5gtango.eu       | 10.100.32.200 |             |            |                                             |
| qual-sp-bcn.5gtango.eu      | 10.120.0.18   | 10.200.16.2 |            |                                             |
| sta-vnv-ath-v4-0.5gtango.eu |               |             |            | SP: sta-sp-ath-v4-0.5gtango.eu              |
| pre-int-vnv-bcn.5gtango.eu  |               |             |            | SP: qual-sp-bcn.5gtango.eu                  |
| int-vnv.5gtango.eu          |               |             |            | SP: qual-sp-ave.5gtango.eu Location: Aveiro |
| openstack-PRD-aveiro        |               |             |            | IP: 172.31.8.16                             |
| openstack-INT-aveiro        |               |             |            | IP: 172.31.12.5                             |
| k8s-aveiro                  |               |             |            | IP: 172.31.13.2                             |
| OSM Athens                  | 10.100.32.200 |             |            | IP: 10.30.0.224                             |
| OSM Aveiro                  | 172.31.12.5   |             |            | IP: 172.31.8.163                            |
# Deployment matrix

| Environment                 | Openstack   | Kubernetes  | WIM (ODL)  | Comment                                     |
|-----------------------------|-------------|-------------|------------|---------------------------------------------|
| pre-int-sp-ath.5gtango.eu   | mock        | 10.200.16.2 | 10.30.0.13 |                                             |
| int-sp-ath.5gtango.eu       | 10.100.19.2 | 10.200.16.2 |            |                                             |
| sta-sp-ath.5gtango.eu       | 10.100.19.2 |             |            |                                             |
| sta-sp-pad.5gtango.eu       | 10.121.0.2  |             |            |                                             |
| sta-sp-ath-v4-0.5gtango.eu  | 10.100.19.2 |             |            |                                             |
| qual-sp-bcn.5gtango.eu      | 10.120.0.18 | 10.200.16.2 | 10.30.0.13 |                                             |
| demo-comm-sp.5gtango.eu     | bcn-internal|             | 10.30.0.13 |                                             |
| demo-industrial-sp.5gtango.eu |           | 10.200.16.2 | 10.30.0.13 |                                           |
| sta-vnv-ath-v4-0.5gtango.eu |             |             |            | SP: sta-sp-ath-v4-0.5gtango.eu              |
| pre-int-vnv-bcn.5gtango.eu  |             |             |            | SP: qual-sp-bcn.5gtango.eu                  |
| int-vnv.5gtango.eu          |             |             |            | SP: qual-sp-ave.5gtango.eu                  |
| sta-vnv-pad.5gtango.eu      |             |             |            | SP: sta-sp-pad.5gtango.eu                   |
| openstack-PRD-aveiro        |             |             |            | IP: 172.31.8.16                             |
| openstack-INT-aveiro        |             |             |            | IP: 172.31.12.5                             |
| openstack-paderborn         |             |             |            | IP: 10.121.0.3                              |
| openstack-detmold           |             |             |            | IP: 10.220.0.2                              |
| k8s-aveiro                  |             |             |            | IP: 172.31.13.2                             |
| k8s-detmold                 |             |             |            | IP: 10.220.0.81                             |
| k8s-paderborn               |             |             |            | IP: 10.121.0.2    <- baremetal              |
| k8s-paderborn-2             |             |             |            | IP: 10.121.0.58                             |
| OSM Athens                  | 10.100.32.200 |           |            | IP: 10.30.0.224                             |
| OSM Aveiro                  | 172.31.12.5 |             |            | IP: 172.31.8.163                            |
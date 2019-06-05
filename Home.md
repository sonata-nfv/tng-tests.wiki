[![Join the chat at https://gitter.im/sonata-nfv/Lobby](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/sonata-nfv/Lobby) 

<p align="center"><img src="https://github.com/sonata-nfv/tng-api-gtw/wiki/images/sonata-5gtango-logo-500px.png" /></p>


# Welcome to the tng-tests wiki!

## Introduction 
This repository is about the 5GTANGO system level testing regime. The 5GTANGO project is developing and integrating three platforms (i) SONATA SP (a NFV MANO solution on steroids); (ii) 5GTANGO Validation and Verification Platform (VnV) and (iii) 5GTANGO Service Development Kit (SDK). In order to be able to validate the performant integration and compatibity with various deployment scenarios we describe and implement particular test cases under different infrasructure setups. This repository serves the purpose of presenting the tools and methodology for preparing the infrastructure, defining the test cases and executing them. 


## [Methodology](methodology.md)

## [DevOps Workflow](devops_wrkflow)

## [Test cases](test_cases)

### SONATA SP 

The SONATA SP tests are available [here](https://github.com/sonata-nfv/tng-tests/tree/master/tests/SP). For now the two tests that are available, do not use Robot framework. 

* [Environment health check](https://github.com/sonata-nfv/tng-tests/tree/master/tests/SP/env_health_check) 
* [Stability test](https://github.com/sonata-nfv/tng-tests/tree/master/tests/SP/stability_instantiation)

### VnV 

For the VnV the implemented test descriptors are available [here](https://github.com/sonata-nfv/tng-tests/tree/master/tests/VnV), the media pilot is used for the implementation of the test. 

### SDK 

## [Test Infrastructure deployment](test_infrastructure_deployment)

* One Openstack based NFVI-PoP 
* One K8s based NFVI-PoP 
* Two or more Openstack based NFVI-PoP w/ or w/o WIM
* Two or more K8s based NFVI-PoP w/ or w/o WIM
* Mix of Openstack/K8s NFVI -PoP  w/ or w/o WIM 

Further information at 5GTANGO [Deployment matrix](https://github.com/sonata-nfv/tng-tests/wiki/deployment_matrix)


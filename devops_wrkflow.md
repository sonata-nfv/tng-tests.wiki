# DevOps based test workflow

## THIS SECTION IS WIP

The steps of the DevOps workflow are:
1. Clone the repository: `git clone https://github.com/sonata-nfv/tng-tests.git`
1. Create a folder in for your test in the route /test/SP/test_name or /test/VNV/test_name
1. Create a README.md with the test description [example](https://github.com/sonata-nfv/tng-tests/blob/master/tests/VnV/test_immersive-media-pilot_e2e-streaming-performance/README.md)
1. Create a file .robot with the definition of the test [example](https://github.com/sonata-nfv/tng-tests/blob/master/tests/VnV/test_immersive-media-pilot_e2e-streaming-performance/test.robot)
1. Create a freestyle job in jenkins

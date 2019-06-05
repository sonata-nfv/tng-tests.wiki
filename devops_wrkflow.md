# DevOps based test workflow
This page describes the way of working followed by 5GTANGO to perform the functional and non-functional tests over the SP and the VnV. 

The steps of the DevOps workflow are:
1. Clone the repository: `git clone https://github.com/sonata-nfv/tng-tests.git`
1. Create a folder in for your test in the route **/test/SP/test_name** or **/test/VNV/test_name**
1. Create a **README.md** with the test description [example](https://github.com/sonata-nfv/tng-tests/blob/master/tests/VnV/test_immersive-media-pilot_e2e-streaming-performance/README.md)
1. Create a file **.robot** with the definition of the test [example](https://github.com/sonata-nfv/tng-tests/blob/master/tests/VnV/test_immersive-media-pilot_e2e-streaming-performance/test.robot)
1. Create a new freestyle job in Jenkins with the following conditions:
    1. The job name is `test-<test-name>-<test-id>`. See the cases [here](https://github.com/sonata-nfv/tng-tests/wiki/test_cases#sp)
    1. For steps 3-7, follow the job example [here](https://jenkins.sonata-nfv.eu/view/test/job/test-NSID1C-1/configure).
 Please don't edit :D
    1. Add a String Parameter with the SP_PATH
    1. Clone the sonata-nfv/tng-test repository 
    1. Under Build tab, choose 'Copy Artifacts from another project' in order to access the packages
    1. Under Build tab, choose 'Execute Shell' and write the commands to execute the test
    1. Under Post-build tab, choose 'Publish Robot Framework test results'
    1. Execute the test
    1. Check the [deployment matrix](https://github.com/sonata-nfv/tng-tests/wiki/deployment_matrix) to select the right place to run your test
    1. The tests will be called from a test control centre job that will parallelize the execution over the environments. So the environment selection should be an environment Variable for the execution. SP_PATH env will be injected.
    1. The results are stored as artifacts to be collected by an analyzer job

If something went wrong, you will receive an email to have a look what's happening.

We will have a [test matrix](https://github.com/sonata-nfv/tng-tests/wiki/Test-Matrix) where we will have the status of all tests.

## Create test case

### Create test file
File name must have `test` string so that it can be recognized by `nosetests`.

### Create test class

Class name must have `Test` string.

Class must be inherited from `testbase.EcsDataPlaneTestBase` or `testbase.EcsControlPlaneTestBase`.

Prepare `setUp()` and `tearDown()` functions.

### Create test function

Function name must have `test` string.

## Run cases

Under `ecstest` dir:

### Export environment vars

`$ source config/fakes3.cfg`

### Run all cases

`$ nosetests`

### Run cases under a dir

`$ nosetests ecstest/testcases/dataplane`

### Run a single test function

`$ nosetests ecstest.testcases.dataplane.object_io_test:TestObjectPostGetDelete.test_1_byte_size`

## References
* [boto s3](http://boto.readthedocs.org/en/latest/s3_tut.html)
* [nose](http://nose.readthedocs.org/en/latest/index.html)
* [testtools](https://pypi.python.org/pypi/testtools/)
* [s3cmd](http://s3tools.org/s3cmd)
* [fake-s3](https://github.com/jubos/fake-s3)
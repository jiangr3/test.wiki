##Python coding guideline

- Follow [PEP 8 - Style Guide for Python Code](https://www.python.org/dev/peps/pep-0008/). Suggest run pep8 checker against a specific file as following:
```
pip install flake8
flake8 xxx.py
```
Or against all of ecstest .py files:
```
tox -e lint
```
- Follow [OpenStack Python Import Style](http://docs.openstack.org/developer/hacking/#imports)
- Use Python 3.x
```
$ sudo pip install virtualenv
$ virtualenv -p /usr/bin/python3 ecstest
Running virtualenv with interpreter /usr/bin/python3
Using base prefix '/usr'
New python executable in ecstest/bin/python3
Also creating executable in ecstest/bin/python
Installing setuptools, pip...done.
$ ls
ecstest  test_root
$ source ecstest/bin/activate 
(ecstest)$ python --version
Python 3.4.0
(ecstest)$ cd ecstest/
(ecstest)$ pip install -r requirements.txt
You are using pip version 6.1.1, however version 7.1.0 is available.
You should consider upgrading via the 'pip install --upgrade pip' command.
Collecting jsonschema>=2.4.0 (from -r requirements.txt (line 1))
  Downloading jsonschema-2.5.1-py2.py3-none-any.whl
Collecting nose>=1.3.6 (from -r requirements.txt (line 2))
  Downloading nose-1.3.7-py3-none-any.whl (154kB)
    100% |████████████████████████████████| 155kB 498kB/s
Collecting nose-timer==0.3.0 (from -r requirements.txt (line 3))
  Downloading nose-timer-0.3.0.tar.gz
...
(ecstest)$ ./runtest object_io_test.py
====================================
Config file : default.cfg
…
Tags        :
Verbose     :
Case/dir    : object_io_test.py
====================================
Run case(s): ./ecstest/testcases/dataplane/object_io_test.py...
..
----------------------------------------------------------------------
Ran 2 tests in 0.811s

OK
(ecstest)$ deactivate
$ python --version
Python 2.7.6
```
More detail information please refer to: http://docs.python-guide.org/en/latest/dev/virtualenvs/

- Include below copyright statement and docstring in header:

##Logging best practice

- Error: If something is wrong so that all test cases cannot be executed, log an error message
- Warn: If case fails, or something is wrong but other cases can be executed, log a warn message
- Info: Print some important messages. Usually related to control flow
- Debug: Print some data. Not related to control flow

##Test object best practice

- small size object suggested use inline temporary string directly
- big or large size object suggested leverage temporary files


## Processing JIRA issues with commit messages 
https://confluence.atlassian.com/display/Cloud/Processing+JIRA+issues+with+commit+messages

##Test case coding common rules

- One function do ONLY one thing
- Usually have ONLY two types of functions. one is to do things, another is to control the code logic flow. one function only deals with one concern will allow many "control" functions share basic "do" functions. improve code readability and possibility of reuse
- Do one test in one function. if fail, easy to tell. For example, if create 1 bucket fail, it might be a connectivity issue. if create 40 buckets fail, it could be a scale issue. separation will make troubleshooting easier.
- Start with _test__ for each test case
- Start with _ for private method

Example:
```
 40     def _create_buckets(self, num_buckets):
 41         '''
 42         Create bucket list
 43         '''
 44         for x in xrange(num_buckets):
 45             bucket_name = BucketName.get_unique_bucket_name()
 46
 47             logger.debug("Create bucket: %s", bucket_name)
 48             self.data_conn.create_bucket(bucket_name)
 49
 50             self.bucket_list.append(bucket_name)
 51
 52     def _assert_bucket_list(self):
 53         '''
 54         Test bucket list that's created
 55         '''
 56         returned_buckets = [
 57             bucket.name for bucket in self.data_conn.get_all_buckets()
 58         ]
 59
 60         self.assertTrue(set(self.bucket_list).issubset(returned_buckets))
 61
 62     def _test_bucket_list(self, num_buckets):
 63         '''
 64         Test bucket list after create
 65         '''
 66         self._create_buckets(num_buckets)
 67         self._assert_bucket_list()
 68
 69     def test_list_single_bucket(self):
 70         '''
 71         JIRA ID: ECSTEST-40
 72         '''
 73         self._test_bucket_list(1)
 74
 75     def test_list_default_num_buckets(self):
 76         """
 77         JIRA ID: ECSTEST-40
 78         """
 79         self._test_bucket_list(constants.DEFAULT_BUCKET_NUMBER)
 80
 81     def test_list_max_buckets(self):
 82         """
 83         JIRA ID: ECSTEST-11
 84         """
 85         self._test_bucket_list(constants.MAX_BUCKET_NUMBER)
```

##range vs. xrange
Please note, in Python 3.x _range_ was re-implemented like _xrange_ in 2.x. There no _xrange_ defined in Python 3.x. Please use _range_ for test case development.

##keep single one blank line at the end of file
Please ensure there's single one blank line at the end of file. Usually, most editors will do this automatically, e.g., vim. Leverage `flake8` to check it will be a good practice.
And if you're using [PyCharm](https://www.jetbrains.com/pycharm/), suggest check `Ensure line feed at file end on Save` from Preferences -> Editor -> General -> Other

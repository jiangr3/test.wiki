### Operating System

Install Ubuntu OS on a virtual or physical machine, e.g., [Ubuntu Server 14.04.2 LTS](http://www.ubuntu.com/download/server)

### Install required dependencies
```
$ sudo apt-get install git
$ sudo apt-get install python-pip
$ sudo pip install boto
$ sudo apt-get install ruby
$ sudo gem install fakes3
$ sudo apt-get install python-flake8
$ sudo pip install nose
$ sudo pip install s3cmd
$ sudo pip install testtools
$ sudo pip install jsonschema
```

### Create virtual env for python 3
```
$ sudo pip install virtualenv
$ virtualenv -p /usr/bin/python3 venv
Running virtualenv with interpreter /usr/bin/python3
Using base prefix '/usr'
New python executable in venv/bin/python3
Also creating executable in venv/bin/python
Installing setuptools, pip...done.
$ ls
ecstest  test_root  venv
$ source venv/bin/activate 
 (venv)$ python --version
Python 3.4.0
...
(venv)$ pip install -r requirements.txt
(venv)$ deactivate
$ python --version
Python 2.7.6

```


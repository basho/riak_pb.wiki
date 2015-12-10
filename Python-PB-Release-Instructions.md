Currently Python has its own version of `riak_pb` which lives out in PyPI:
* [Python 2](https://pypi.python.org/pypi/riak_pb)
* [Python 3](https://pypi.python.org/pypi/python3_riak_pb)

These releases are manually built on developer machines and automagically uploaded to PyPI.  There are two prerequisites for being able to release to PyPI.  First you need to have a [PGP Key](https://www.gnupg.org/documentation/howtos.html) and second, you need to be an administrator for those projects in PyPI.

For all versions of Python, the environment variable `RELEASE_GPG_KEYNAME` needs to be set to the key currently registered with PyPI, e.g. `export RELEASE_GPG_KEYNAME=CC8E4844`.  You will also need this `.pypirc` file in your home directory:
```
[server-login]
username:<pipy username>
password:<pipy password>
```

For each version you'll need to build a new version-specific egg distribution.  These versions must be in your path to make the release:
* `python2.6`
* `python2.7`
* `python3.3`
* `python3.4`

For Python 2.x the release is done with the `make python_release` command and for Python 3.x use `make python3_release`.  It is best to have a squeaky clean clone before releasing because the setuptools build dependencies are a little wonky and things might not work properly.


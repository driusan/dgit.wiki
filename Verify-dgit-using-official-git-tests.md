It is possible to use the official git tests to verify dgit both in terms of correctness and completeness. This guide covers how to set up the test environment and run the tests.

* Clone the [git](https://github.com/git/git) repository into a directory $GIT
* Build it (run make)
* Delete the git and git-init executables at the top of the repository
* Create a shell script in place of git-init that just calls 'git init'
```
#!/bin/bash

$GIT/git init "$@"
```
* Go install github.com/driusan/dgit
* Make a symbolic link from $GOPATH/bin/dgit to $GIT/git (ln -s $GOPATH/bin/dgit $GIT/git)
* Chdir into $GIT/t
* make t0000-basic.sh

Note that each .sh file in the directory is a set of test cases. You can run individual ones by running make <file.sh> or all of them by just running make.
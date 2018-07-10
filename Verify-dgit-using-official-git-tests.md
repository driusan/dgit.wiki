It is possible to use the official git tests to verify dgit both in terms of correctness and completeness. This guide covers how to set up the test environment and run the tests.

* Clone the [git](https://github.com/git/git) repository into a directory $GIT
* Build it (run make)
* Delete the git executable at the top of the repository
* Go install github.com/driusan/dgit
* Make a symbolic link from $GOPATH/bin/dgit to $GIT/git (ln -s $GOPATH/bin/dgit $GIT/git)
* Chdir into $GIT/t
* make
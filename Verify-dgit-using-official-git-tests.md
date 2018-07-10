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

## Results

As of July 2018, the git test suite was run on the t0*.sh scripts, which cover much of the core git functionality. The results were that dgit hanged three times (bugs have already been raised for these), passed 717 tests and failed 2154 tests. The themes for many of the failures are the hangs, broken dgit config functionality, missing subcommands (e.g. check-ignore, tag, archive) and missing crlf mapping functionality. 

Here is a copy of the filtered log.

```
#		> # passed all 3 test(s)
#		> # failed 1 among 3 test(s)
#		> # passed all remaining 1 test(s)
#		> # passed all remaining 1 test(s)
#		> # failed 1 among remaining 2 test(s)
#		> # failed 3 among remaining 7 test(s)
#		> # failed 1 among 3 test(s)
#		> # failed 1 among 3 test(s)
#			> # passed all 3 test(s)
#			> # passed all 6 test(s)
#			> # passed all 6 test(s)
#		> # passed all 6 test(s)
#		> # passed all 6 test(s)
#		> # passed all 6 test(s)
#		> # passed all 6 test(s)
#		> # passed all 6 test(s)
#		> # passed all 6 test(s)
#		> # passed all 6 test(s)
#		> # passed all 6 test(s)
#		> # passed all 6 test(s)
#		> # passed all 6 test(s)
#		> # passed all 6 test(s)
#		> # passed all 6 test(s)
#		> # passed all 6 test(s)
#		> # failed 2 among 2 test(s)
# failed 45 among 78 test(s)
# failed 28 among 44 test(s)
# failed 13 among 14 test(s)
# failed 22 among 24 test(s)
# passed all 5 test(s)
# failed 3 among 5 test(s)
# passed all 67 test(s)
# failed 5 among 6 test(s)
# failed 393 among 394 test(s)
# passed all 3 test(s)
# passed all 10 test(s)
# passed all 15 test(s)
# failed 6 among 8 test(s)
# failed 31 among 36 test(s)
# failed 25 among 26 test(s)
# failed 1 among 2 test(s)
# failed 1 among 2 test(s)
# failed 2 among 3 test(s)
# failed 1 among 2 test(s)
# failed 5 among 6 test(s)
# failed 1273 among 1418 test(s)
# failed 13 among 14 test(s)
# failed 20 among 26 test(s)
# passed all 48 test(s)
# failed 15 among 16 test(s)
# failed 6 among remaining 7 test(s)
# failed 2 among 3 test(s)
# failed 5 among 11 test(s)
# failed 68 among 189 test(s)
# failed 1 among 13 test(s)
# passed all 2 test(s)
# passed all 9 test(s)
# passed all 8 test(s)
# passed all 4 test(s)
# passed all 5 test(s)
# passed all 8 test(s)
# failed 18 among 21 test(s)
# failed 6 among 6 test(s)
# failed 7 among 8 test(s)
# passed all 11 test(s)
# passed all 16 test(s)
# failed 4 among 8 test(s)
# failed 1 among 2 test(s)
# passed all 8 test(s)
# passed all 3 test(s)
# failed 19 among 21 test(s)
# failed 31 among 31 test(s)
# failed 44 among 46 test(s)
```

These are the unrecognized git commands from the tests:

```
Unknown git command aliasedinit.
Unknown git command am.
Unknown git command archive.
Unknown git command check-attr.
Unknown git command check-ignore.
Unknown git command credential-cache.
Unknown git command credential.
Unknown git command for-each-ref.
Unknown git command help.
Unknown git command ls-remote.
Unknown git command mv.
Unknown git command reflog.
Unknown git command revisions.
Unknown git command rm.
Unknown git command script.
Unknown git command sh-i18n.
Unknown git command show.
Unknown git command stripspace.
Unknown git command submodule.
Unknown git command tag.
Unknown git command var.
Unknown git command worktree.
```

Here are some flags that are missing or have discrepancies:

```
git --bare init <somerepo> # Note the --bare is before the init subcommand
git init --shared=...
git init --separate-git-dir
git -c key=value # Override a config value only for the length of this command
git diff --cached # Diff the index
git diff --exit-code
git diff-tree -M
git ls-files --eol
git ls-files -X
git hash-object --no-filters
```
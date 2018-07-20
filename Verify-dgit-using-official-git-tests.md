It is possible to use the official git tests to verify dgit both in terms of correctness and completeness. This guide covers how to set up the test environment and run the tests.

There is a Unix bash script run-official-tests that will clone the official git repository at the supported version tag (2.8.0 at the time of writing), builds it and runs make with the arguments you provide to the script. For example, to run the basic test suite you can run ```./run-official-tests.sh t0000-basic.sh``` to run just that one suite. If you want to run all suites you can provide no arguments at all and it will go through the hundreds of test suites. If you provide to make the "-i" flag then it will run the specified test suites and not fail on the first error. Note that you can run this script multiple times and it will short-cut much of the setup the second and subsequent times.

Once you run the script once the test suites can be found in the official-git/t directory. Each script is written as a bash shell script that you can read to discover how they work. Note that make only gives rather limited output. You can get more detailed output from a test suite by executing it directly. There are details in the README in that folder. As a simple example, you can run ```sh ./t0000-basic.sh -v``` to get verbose output. The "-i" and "-d" flags can also be very helpful when trying to track down the cause of test failures.

Many of the tests are going to fail for now. The output can be very noisy. Here is a command that will run all of the zero-level test suites and show only the pass/fail with a small description of the test.

```
./run-official-tests.sh | grep -E '^not ok|^ok'
```

There are times when dgit hangs running the suites. If you notice that it gets stuck for a long time you can run ```killall dgit``` to free it to run the remainder of the tests.

## Results

As of July 2018, the git test suite was run on the t0*.sh scripts, which cover much of the core git functionality. The results were that dgit hanged three times (bugs have already been raised for these), passed 676 tests and failed 2059 tests. The themes for many of the failures is the hang, broken dgit config functionality, missing subcommands (e.g. check-ignore, tag, archive) and missing crlf mapping functionality.

Note that parts of the git test suite use a separate `test-helper` command built with git to test git internals and don't invoke dgit. These will spuriously report success.

Here is a list of commands that were touched in the tests but not yet implemented:

```
Unknown git command am.
Unknown git command archive.
Unknown git command check-attr.
Unknown git command check-ignore.
Unknown git command credential-cache.
Unknown git command credential.
Unknown git command for-each-ref.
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
git diff --exit-code
git diff-tree -M
git ls-files --eol
git ls-files -X
git hash-object --no-filters
```

Here is a copy of the filtered log.

```
ok 1 - verify that the running shell supports "local"
ok 2 - .git/objects should be empty after git init in an empty repo
ok 3 - .git/objects should have 3 subdirectories
ok 4 - success is reported like this
not ok 5 - pretend we have a fully passing test suite
not ok 6 - pretend we have a partially passing test suite
not ok 7 - pretend we have a known breakage
not ok 8 - pretend we have fixed a known breakage
not ok 9 - pretend we have fixed one of two known breakages (run in sub test-lib)
not ok 10 - pretend we have a pass, fail, and known breakage
not ok 11 - pretend we have a mix of all possible results
not ok 12 - test --verbose
not ok 13 - test --verbose-only
not ok 14 - GIT_SKIP_TESTS
not ok 15 - GIT_SKIP_TESTS several tests
not ok 16 - GIT_SKIP_TESTS sh pattern
not ok 17 - --run basic
not ok 18 - --run with a range
not ok 19 - --run with two ranges
not ok 20 - --run with a left open range
not ok 21 - --run with a right open range
not ok 22 - --run with basic negation
not ok 23 - --run with two negations
not ok 24 - --run a range and negation
not ok 25 - --run range negation
not ok 26 - --run include, exclude and include
not ok 27 - --run include, exclude and include, comma separated
not ok 28 - --run exclude and include
not ok 29 - --run empty selectors
not ok 30 - --run invalid range start
not ok 31 - --run invalid range end
not ok 32 - --run invalid selector
ok 33 - test runs if prerequisite is satisfied
ok 34 # skip unmet prerequisite causes test to be skipped (missing DONTHAVEIT)
ok 35 - test runs if prerequisites are satisfied
ok 36 # skip unmet prerequisites causes test to be skipped (missing DONTHAVEIT of HAVEIT,DONTHAVEIT)
ok 37 # skip unmet prerequisites causes test to be skipped (missing DONTHAVEIT of DONTHAVEIT,HAVEIT)
ok 38 - test runs if lazy prereq is satisfied
ok 39 # skip missing lazy prereqs skip tests (missing !LAZY_TRUE)
ok 40 - negative lazy prereqs checked
ok 41 # skip missing negative lazy prereqs will skip (missing LAZY_FALSE)
ok 42 - tests clean up after themselves
not ok 43 - tests clean up even on failures
ok 44 - git update-index without --add should fail adding
ok 45 - git update-index with --add should succeed
ok 46 - writing tree out with git write-tree
ok 47 - validate object ID of a known tree
ok 48 - git update-index without --remove should fail removing
ok 49 - git update-index with --remove should be able to remove
ok 50 - git write-tree should be able to write an empty tree
ok 51 - validate object ID of a known tree
ok 52 - adding various types of objects with git update-index --add
ok 53 - showing stage with git ls-files --stage
not ok 54 - validate git ls-files output for a known tree
ok 55 - writing tree out with git write-tree
ok 56 - validate object ID for a known tree
ok 57 - showing tree with git ls-tree
ok 58 - git ls-tree output for a known tree
ok 59 - showing tree with git ls-tree -r
ok 60 - git ls-tree -r output for a known tree
ok 61 - showing tree with git ls-tree -r -t
ok 62 - git ls-tree -r output for a known tree
ok 63 - writing partial tree out with git write-tree --prefix
ok 64 - validate object ID for a known tree
ok 65 - writing partial tree out with git write-tree --prefix
ok 66 - validate object ID for a known tree
ok 67 - put invalid objects into the index
not ok 68 - writing this tree without --missing-ok
ok 69 - writing this tree with --missing-ok
ok 70 - git read-tree followed by write-tree should be idempotent
not ok 71 - validate git diff-files output for a know cache/work tree state
ok 72 - git update-index --refresh should succeed
not ok 73 - no diff after checkout and git update-index --refresh
not ok 74 - git commit-tree records the correct tree in a commit
not ok 75 - git commit-tree records the correct parent in a commit
not ok 76 - git commit-tree omits duplicated parent in a commit
not ok 77 - update-index D/F conflict
not ok 78 - very long name in the index handled sanely
not ok 1 - plain
not ok 2 - plain nested in bare
not ok 3 - plain through aliased command, outside any git repo
not ok 4 - plain nested through aliased command
not ok 5 - plain nested in bare through aliased command
not ok 6 - No extra GIT_* on alias scripts
not ok 7 - plain with GIT_WORK_TREE
not ok 8 - plain bare
ok 9 - plain bare with GIT_WORK_TREE
not ok 10 - GIT_DIR bare
not ok 11 - init --bare
not ok 12 - GIT_DIR non-bare
not ok 13 - GIT_DIR & GIT_WORK_TREE (1)
ok 14 - GIT_DIR & GIT_WORK_TREE (2)
not ok 15 - reinit
not ok 16 - init with --template
not ok 17 - init with --template (blank)
not ok 18 - init with init.templatedir set
not ok 19 - init --bare/--shared overrides system/global config
not ok 20 - init honors global core.sharedRepository
not ok 21 - init allows insanely long --template
ok 22 - init creates a new directory
ok 23 - init creates a new bare directory
ok 24 - init recreates a directory
ok 25 - init recreates a new bare directory
ok 26 - init creates a new deep directory
not ok 27 - init creates a new deep directory (umask vs. shared)
ok 28 - init notices EEXIST (1)
ok 29 - init notices EEXIST (2)
ok 30 - init notices EPERM
not ok 31 - init creates a new bare directory with global --bare
not ok 32 - init prefers command line to GIT_DIR
not ok 33 - init with separate gitdir
ok 34 - init in long base path
ok 35 - init in long restricted base path
not ok 36 - re-init on .git file
not ok 37 - re-init to update git link
not ok 38 - re-init to move gitdir
not ok 39 - re-init to move gitdir symlink
ok 40 # skip .git hidden (missing MINGW)
ok 41 # skip bare git dir not hidden (missing MINGW)
not ok 42 - remote init from does not use config from cwd
not ok 43 - re-init from a linked worktree
ok 44 # skip redirect std handles (missing MINGW)
ok 1 - initial setup
not ok 2 - bad setup: invalid .git file format
not ok 3 - bad setup: invalid .git file path
not ok 4 - final setup + check rev-parse --git-dir
not ok 5 - check hash-object
not ok 6 - check cat-file
not ok 7 - check update-index
not ok 8 - check write-tree
not ok 9 - check commit-tree
ok 10 - check rev-list
not ok 11 - setup_git_dir twice in subdir
not ok 12 - enter_repo non-strict mode
not ok 13 - enter_repo linked checkout
not ok 14 - enter_repo strict mode
ok 1 - open-quoted pathname
ok 2 - setup
ok 3 - command line checks
not ok 4 - attribute test
not ok 5 - attribute matching is case sensitive when core.ignorecase=0
not ok 6 - attribute matching is case insensitive when core.ignorecase=1
not ok 7 - additional case insensitivity tests
not ok 8 - unnormalized paths
not ok 9 - relative paths
not ok 10 - prefixes are not confused with leading directories
not ok 11 - core.attributesfile
not ok 12 - attribute test: read paths from stdin
not ok 13 - attribute test: --all option
not ok 14 - attribute test: --cached option
not ok 15 - root subdir attribute test
not ok 16 - negative patterns
not ok 17 - patterns starting with exclamation
not ok 18 - "**" test
not ok 19 - "**" with no slashes test
not ok 20 - using --git-dir and --work-tree
not ok 21 - setup bare
not ok 22 - bare repository: check that .gitattribute is ignored
not ok 23 - bare repository: check that --cached honors index
not ok 24 - bare repository: test info/attributes
ok 1 - setup
ok 2 - write-tree should notice unwritable repository
ok 3 - commit should notice unwritable repository
ok 4 - update-index should notice unwritable repository
ok 5 - add should notice unwritable repository
ok 1 - sigchain works
not ok 2 - signals are propagated using shell convention
ok 3 - create blob
not ok 4 - a constipated git dies with SIGPIPE
not ok 5 - a constipated git dies with SIGPIPE even if parent ignores it
ok 1 - relative date (5 seconds ago)
ok 2 - relative date (5 minutes ago)
ok 3 - relative date (5 hours ago)
ok 4 - relative date (5 days ago)
ok 5 - relative date (3 weeks ago)
ok 6 - relative date (5 months ago)
ok 7 - relative date (1 year, 2 months ago)
ok 8 - relative date (1 year, 9 months ago)
ok 9 - relative date (20 years ago)
ok 10 - relative date (12 months ago)
ok 11 - relative date (2 years ago)
ok 12 - show date (iso8601:1466000000 +0200)
ok 13 - show date (iso8601-strict:1466000000 +0200)
ok 14 - show date (rfc2822:1466000000 +0200)
ok 15 - show date (short:1466000000 +0200)
ok 16 - show date (default:1466000000 +0200)
ok 17 - show date (raw:1466000000 +0200)
ok 18 - show date (unix:1466000000 +0200)
ok 19 - show date (iso-local:1466000000 +0200)
ok 20 - show date (raw-local:1466000000 +0200)
ok 21 - show date (unix-local:1466000000 +0200)
ok 22 - show date (format:%z:1466000000 +0200)
ok 23 - show date (format-local:%z:1466000000 +0200)
ok 24 - show date (format:%Z:1466000000 +0200)
ok 25 - show date (format-local:%Z:1466000000 +0200)
ok 26 - show date (format:%%z:1466000000 +0200)
ok 27 - show date (format-local:%%z:1466000000 +0200)
ok 28 - show date (format:%Y-%m-%d %H:%M:%S:1466000000 +0200)
ok 29 - show date (format-local:%Y-%m-%d %H:%M:%S:1466000000 +0200)
ok 30 - show date (iso:5758122296 -0400)
ok 31 - show date (iso-local:5758122296 -0400)
ok 32 - parse date (2008)
ok 33 - parse date (2008-02)
ok 34 - parse date (2008-02-14)
ok 35 - parse date (2008-02-14 20:30:45)
ok 36 - parse date (2008-02-14 20:30:45 -0500)
ok 37 - parse date (2008-02-14 20:30:45 -0015)
ok 38 - parse date (2008-02-14 20:30:45 -5)
ok 39 - parse date (2008-02-14 20:30:45 -5:)
ok 40 - parse date (2008-02-14 20:30:45 -05)
ok 41 - parse date (2008-02-14 20:30:45 -:30)
ok 42 - parse date (2008-02-14 20:30:45 -05:00)
ok 43 - parse date (2008-02-14 20:30:45 TZ=EST5)
ok 44 - parse approxidate (now)
ok 45 - parse approxidate (5 seconds ago)
ok 46 - parse approxidate (5.seconds.ago)
ok 47 - parse approxidate (10.minutes.ago)
ok 48 - parse approxidate (yesterday)
ok 49 - parse approxidate (3.days.ago)
ok 50 - parse approxidate (3.weeks.ago)
ok 51 - parse approxidate (3.months.ago)
ok 52 - parse approxidate (2.years.3.months.ago)
ok 53 - parse approxidate (6am yesterday)
ok 54 - parse approxidate (6pm yesterday)
ok 55 - parse approxidate (3:00)
ok 56 - parse approxidate (15:00)
ok 57 - parse approxidate (noon today)
ok 58 - parse approxidate (noon yesterday)
ok 59 - parse approxidate (last tuesday)
ok 60 - parse approxidate (July 5th)
ok 61 - parse approxidate (06/05/2009)
ok 62 - parse approxidate (06.05.2009)
ok 63 - parse approxidate (Jun 6, 5AM)
ok 64 - parse approxidate (5AM Jun 6)
ok 65 - parse approxidate (6AM, June 7, 2009)
ok 66 - parse approxidate (2008-12-01)
ok 67 - parse approxidate (2009-12-01)
not ok 1 - get GIT_AUTHOR_IDENT
not ok 2 - get GIT_COMMITTER_IDENT
ok 3 - requested identites are strict
not ok 4 - git var -l lists variables
not ok 5 - git var -l lists config
ok 6 - listing and asking for variables are exclusive
ok 1 - setup
ok 2 - . corner-case
ok 3 - . corner-case with -q
ok 4 - . corner-case with --quiet
ok 5 - . corner-case with -v
not ok 6 - . corner-case with -v -n
not ok 7 - . corner-case with -v --non-matching
ok 8 - . corner-case with --verbose
not ok 9 - . corner-case with --verbose -n
not ok 10 - . corner-case with --verbose --non-matching
not ok 11 - empty command line
not ok 12 - empty command line with -q
not ok 13 - empty command line with --quiet
not ok 14 - empty command line with -v
not ok 15 - empty command line with -v -n
not ok 16 - empty command line with -v --non-matching
not ok 17 - empty command line with --verbose
not ok 18 - empty command line with --verbose -n
not ok 19 - empty command line with --verbose --non-matching
not ok 20 - --stdin with empty STDIN
not ok 21 - --stdin with empty STDIN with -q
not ok 22 - --stdin with empty STDIN with --quiet
not ok 23 - --stdin with empty STDIN with -v
not ok 24 - --stdin with empty STDIN with -v -n
not ok 25 - --stdin with empty STDIN with -v --non-matching
not ok 26 - --stdin with empty STDIN with --verbose
not ok 27 - --stdin with empty STDIN with --verbose -n
not ok 28 - --stdin with empty STDIN with --verbose --non-matching
not ok 29 - -q with multiple args
not ok 30 - --quiet with multiple args
not ok 31 - -q -v
not ok 32 - --quiet -v
not ok 33 - -q --verbose
not ok 34 - --quiet --verbose
not ok 35 - --quiet with multiple args
not ok 36 - erroneous use of --
not ok 37 - erroneous use of -- with -q
not ok 38 - erroneous use of -- with --quiet
not ok 39 - erroneous use of -- with -v
not ok 40 - erroneous use of -- with -v -n
not ok 41 - erroneous use of -- with -v --non-matching
not ok 42 - erroneous use of -- with --verbose
not ok 43 - erroneous use of -- with --verbose -n
not ok 44 - erroneous use of -- with --verbose --non-matching
not ok 45 - --stdin with superfluous arg
not ok 46 - --stdin with superfluous arg with -q
not ok 47 - --stdin with superfluous arg with --quiet
not ok 48 - --stdin with superfluous arg with -v
not ok 49 - --stdin with superfluous arg with -v -n
not ok 50 - --stdin with superfluous arg with -v --non-matching
not ok 51 - --stdin with superfluous arg with --verbose
not ok 52 - --stdin with superfluous arg with --verbose -n
not ok 53 - --stdin with superfluous arg with --verbose --non-matching
not ok 54 - --stdin -z with superfluous arg
not ok 55 - --stdin -z with superfluous arg with -q
not ok 56 - --stdin -z with superfluous arg with --quiet
not ok 57 - --stdin -z with superfluous arg with -v
not ok 58 - --stdin -z with superfluous arg with -v -n
not ok 59 - --stdin -z with superfluous arg with -v --non-matching
not ok 60 - --stdin -z with superfluous arg with --verbose
not ok 61 - --stdin -z with superfluous arg with --verbose -n
not ok 62 - --stdin -z with superfluous arg with --verbose --non-matching
not ok 63 - -z without --stdin
not ok 64 - -z without --stdin with -q
not ok 65 - -z without --stdin with --quiet
not ok 66 - -z without --stdin with -v
not ok 67 - -z without --stdin with -v -n
not ok 68 - -z without --stdin with -v --non-matching
not ok 69 - -z without --stdin with --verbose
not ok 70 - -z without --stdin with --verbose -n
not ok 71 - -z without --stdin with --verbose --non-matching
not ok 72 - -z without --stdin and superfluous arg
not ok 73 - -z without --stdin and superfluous arg with -q
not ok 74 - -z without --stdin and superfluous arg with --quiet
not ok 75 - -z without --stdin and superfluous arg with -v
not ok 76 - -z without --stdin and superfluous arg with -v -n
not ok 77 - -z without --stdin and superfluous arg with -v --non-matching
not ok 78 - -z without --stdin and superfluous arg with --verbose
not ok 79 - -z without --stdin and superfluous arg with --verbose -n
not ok 80 - -z without --stdin and superfluous arg with --verbose --non-matching
not ok 81 - needs work tree
not ok 82 - needs work tree with -q
not ok 83 - needs work tree with --quiet
not ok 84 - needs work tree with -v
not ok 85 - needs work tree with -v -n
not ok 86 - needs work tree with -v --non-matching
not ok 87 - needs work tree with --verbose
not ok 88 - needs work tree with --verbose -n
not ok 89 - needs work tree with --verbose --non-matching
ok 90 - non-existent file at top-level not ignored
ok 91 - non-existent file at top-level not ignored with -q
ok 92 - non-existent file at top-level not ignored with --quiet
ok 93 - non-existent file at top-level not ignored with -v
not ok 94 - non-existent file at top-level not ignored with -v -n
not ok 95 - non-existent file at top-level not ignored with -v --non-matching
ok 96 - non-existent file at top-level not ignored with --verbose
not ok 97 - non-existent file at top-level not ignored with --verbose -n
not ok 98 - non-existent file at top-level not ignored with --verbose --non-matching
ok 99 - non-existent file at top-level not ignored with --no-index
ok 100 - non-existent file at top-level not ignored with --no-index -q
ok 101 - non-existent file at top-level not ignored with --no-index --quiet
ok 102 - non-existent file at top-level not ignored with --no-index -v
not ok 103 - non-existent file at top-level not ignored with --no-index -v -n
not ok 104 - non-existent file at top-level not ignored with --no-index -v --non-matching
ok 105 - non-existent file at top-level not ignored with --no-index --verbose
not ok 106 - non-existent file at top-level not ignored with --no-index --verbose -n
not ok 107 - non-existent file at top-level not ignored with --no-index --verbose --non-matching
not ok 108 - non-existent file at top-level ignored
not ok 109 - non-existent file at top-level ignored with -q
not ok 110 - non-existent file at top-level ignored with --quiet
not ok 111 - non-existent file at top-level ignored with -v
not ok 112 - non-existent file at top-level ignored with -v -n
not ok 113 - non-existent file at top-level ignored with -v --non-matching
not ok 114 - non-existent file at top-level ignored with --verbose
not ok 115 - non-existent file at top-level ignored with --verbose -n
not ok 116 - non-existent file at top-level ignored with --verbose --non-matching
not ok 117 - non-existent file at top-level ignored with --no-index
not ok 118 - non-existent file at top-level ignored with --no-index -q
not ok 119 - non-existent file at top-level ignored with --no-index --quiet
not ok 120 - non-existent file at top-level ignored with --no-index -v
not ok 121 - non-existent file at top-level ignored with --no-index -v -n
not ok 122 - non-existent file at top-level ignored with --no-index -v --non-matching
not ok 123 - non-existent file at top-level ignored with --no-index --verbose
not ok 124 - non-existent file at top-level ignored with --no-index --verbose -n
not ok 125 - non-existent file at top-level ignored with --no-index --verbose --non-matching
ok 126 - existing untracked file at top-level not ignored
ok 127 - existing untracked file at top-level not ignored with -q
ok 128 - existing untracked file at top-level not ignored with --quiet
ok 129 - existing untracked file at top-level not ignored with -v
not ok 130 - existing untracked file at top-level not ignored with -v -n
not ok 131 - existing untracked file at top-level not ignored with -v --non-matching
ok 132 - existing untracked file at top-level not ignored with --verbose
not ok 133 - existing untracked file at top-level not ignored with --verbose -n
not ok 134 - existing untracked file at top-level not ignored with --verbose --non-matching
ok 135 - existing untracked file at top-level not ignored with --no-index
ok 136 - existing untracked file at top-level not ignored with --no-index -q
ok 137 - existing untracked file at top-level not ignored with --no-index --quiet
ok 138 - existing untracked file at top-level not ignored with --no-index -v

not ok 139 - existing untracked file at top-level not ignored with --no-index -v -n
not ok 140 - existing untracked file at top-level not ignored with --no-index -v --non-matching
ok 141 - existing untracked file at top-level not ignored with --no-index --verbose
not ok 142 - existing untracked file at top-level not ignored with --no-index --verbose -n
not ok 143 - existing untracked file at top-level not ignored with --no-index --verbose --non-matching
ok 144 - existing tracked file at top-level not ignored
ok 145 - existing tracked file at top-level not ignored with -q
ok 146 - existing tracked file at top-level not ignored with --quiet
ok 147 - existing tracked file at top-level not ignored with -v
not ok 148 - existing tracked file at top-level not ignored with -v -n
not ok 149 - existing tracked file at top-level not ignored with -v --non-matching
ok 150 - existing tracked file at top-level not ignored with --verbose
not ok 151 - existing tracked file at top-level not ignored with --verbose -n
not ok 152 - existing tracked file at top-level not ignored with --verbose --non-matching
not ok 153 - existing tracked file at top-level shown as ignored with --no-index
not ok 154 - existing tracked file at top-level shown as ignored with --no-index -q
not ok 155 - existing tracked file at top-level shown as ignored with --no-index --quiet
not ok 156 - existing tracked file at top-level shown as ignored with --no-index -v
not ok 157 - existing tracked file at top-level shown as ignored with --no-index -v -n
not ok 158 - existing tracked file at top-level shown as ignored with --no-index -v --non-matching
not ok 159 - existing tracked file at top-level shown as ignored with --no-index --verbose
not ok 160 - existing tracked file at top-level shown as ignored with --no-index --verbose -n
not ok 161 - existing tracked file at top-level shown as ignored with --no-index --verbose --non-matching
not ok 162 - existing untracked file at top-level ignored
not ok 163 - existing untracked file at top-level ignored with -q
not ok 164 - existing untracked file at top-level ignored with --quiet
not ok 165 - existing untracked file at top-level ignored with -v
not ok 166 - existing untracked file at top-level ignored with -v -n
not ok 167 - existing untracked file at top-level ignored with -v --non-matching
not ok 168 - existing untracked file at top-level ignored with --verbose
not ok 169 - existing untracked file at top-level ignored with --verbose -n
not ok 170 - existing untracked file at top-level ignored with --verbose --non-matching
not ok 171 - existing untracked file at top-level ignored with --no-index
not ok 172 - existing untracked file at top-level ignored with --no-index -q
not ok 173 - existing untracked file at top-level ignored with --no-index --quiet
not ok 174 - existing untracked file at top-level ignored with --no-index -v
not ok 175 - existing untracked file at top-level ignored with --no-index -v -n
not ok 176 - existing untracked file at top-level ignored with --no-index -v --non-matching
not ok 177 - existing untracked file at top-level ignored with --no-index --verbose
not ok 178 - existing untracked file at top-level ignored with --no-index --verbose -n
not ok 179 - existing untracked file at top-level ignored with --no-index --verbose --non-matching
not ok 180 - mix of file types at top-level
not ok 181 - mix of file types at top-level with -v
not ok 182 - mix of file types at top-level with -v -n
not ok 183 - mix of file types at top-level with -v --non-matching
not ok 184 - mix of file types at top-level with --verbose
not ok 185 - mix of file types at top-level with --verbose -n
not ok 186 - mix of file types at top-level with --verbose --non-matching
not ok 187 - mix of file types at top-level with --no-index
not ok 188 - mix of file types at top-level with --no-index -v
not ok 189 - mix of file types at top-level with --no-index -v -n
not ok 190 - mix of file types at top-level with --no-index -v --non-matching
not ok 191 - mix of file types at top-level with --no-index --verbose
not ok 192 - mix of file types at top-level with --no-index --verbose -n
not ok 193 - mix of file types at top-level with --no-index --verbose --non-matching
ok 194 - non-existent file in subdir a/ not ignored
ok 195 - non-existent file in subdir a/ not ignored with -q
ok 196 - non-existent file in subdir a/ not ignored with --quiet
ok 197 - non-existent file in subdir a/ not ignored with -v
not ok 198 - non-existent file in subdir a/ not ignored with -v -n
not ok 199 - non-existent file in subdir a/ not ignored with -v --non-matching
ok 200 - non-existent file in subdir a/ not ignored with --verbose
not ok 201 - non-existent file in subdir a/ not ignored with --verbose -n
not ok 202 - non-existent file in subdir a/ not ignored with --verbose --non-matching
ok 203 - non-existent file in subdir a/ not ignored with --no-index
ok 204 - non-existent file in subdir a/ not ignored with --no-index -q
ok 205 - non-existent file in subdir a/ not ignored with --no-index --quiet
ok 206 - non-existent file in subdir a/ not ignored with --no-index -v
not ok 207 - non-existent file in subdir a/ not ignored with --no-index -v -n
not ok 208 - non-existent file in subdir a/ not ignored with --no-index -v --non-matching
ok 209 - non-existent file in subdir a/ not ignored with --no-index --verbose
not ok 210 - non-existent file in subdir a/ not ignored with --no-index --verbose -n
not ok 211 - non-existent file in subdir a/ not ignored with --no-index --verbose --non-matching
not ok 212 - non-existent file in subdir a/ ignored
not ok 213 - non-existent file in subdir a/ ignored with -q
not ok 214 - non-existent file in subdir a/ ignored with --quiet
not ok 215 - non-existent file in subdir a/ ignored with -v
not ok 216 - non-existent file in subdir a/ ignored with -v -n
not ok 217 - non-existent file in subdir a/ ignored with -v --non-matching
not ok 218 - non-existent file in subdir a/ ignored with --verbose
not ok 219 - non-existent file in subdir a/ ignored with --verbose -n
not ok 220 - non-existent file in subdir a/ ignored with --verbose --non-matching
not ok 221 - non-existent file in subdir a/ ignored with --no-index
not ok 222 - non-existent file in subdir a/ ignored with --no-index -q
not ok 223 - non-existent file in subdir a/ ignored with --no-index --quiet
not ok 224 - non-existent file in subdir a/ ignored with --no-index -v
not ok 225 - non-existent file in subdir a/ ignored with --no-index -v -n
not ok 226 - non-existent file in subdir a/ ignored with --no-index -v --non-matching
not ok 227 - non-existent file in subdir a/ ignored with --no-index --verbose
not ok 228 - non-existent file in subdir a/ ignored with --no-index --verbose -n
not ok 229 - non-existent file in subdir a/ ignored with --no-index --verbose --non-matching
ok 230 - existing untracked file in subdir a/ not ignored
ok 231 - existing untracked file in subdir a/ not ignored with -q
ok 232 - existing untracked file in subdir a/ not ignored with --quiet
ok 233 - existing untracked file in subdir a/ not ignored with -v
not ok 234 - existing untracked file in subdir a/ not ignored with -v -n
not ok 235 - existing untracked file in subdir a/ not ignored with -v --non-matching
ok 236 - existing untracked file in subdir a/ not ignored with --verbose
not ok 237 - existing untracked file in subdir a/ not ignored with --verbose -n
not ok 238 - existing untracked file in subdir a/ not ignored with --verbose --non-matching
ok 239 - existing untracked file in subdir a/ not ignored with --no-index
ok 240 - existing untracked file in subdir a/ not ignored with --no-index -q
ok 241 - existing untracked file in subdir a/ not ignored with --no-index --quiet
ok 242 - existing untracked file in subdir a/ not ignored with --no-index -v
not ok 243 - existing untracked file in subdir a/ not ignored with --no-index -v -n
not ok 244 - existing untracked file in subdir a/ not ignored with --no-index -v --non-matching
ok 245 - existing untracked file in subdir a/ not ignored with --no-index --verbose
not ok 246 - existing untracked file in subdir a/ not ignored with --no-index --verbose -n
not ok 247 - existing untracked file in subdir a/ not ignored with --no-index --verbose --non-matching
ok 248 - existing tracked file in subdir a/ not ignored
ok 249 - existing tracked file in subdir a/ not ignored with -q
ok 250 - existing tracked file in subdir a/ not ignored with --quiet
ok 251 - existing tracked file in subdir a/ not ignored with -v
not ok 252 - existing tracked file in subdir a/ not ignored with -v -n
not ok 253 - existing tracked file in subdir a/ not ignored with -v --non-matching
ok 254 - existing tracked file in subdir a/ not ignored with --verbose
not ok 255 - existing tracked file in subdir a/ not ignored with --verbose -n
not ok 256 - existing tracked file in subdir a/ not ignored with --verbose --non-matching
not ok 257 - existing tracked file in subdir a/ shown as ignored with --no-index
not ok 258 - existing tracked file in subdir a/ shown as ignored with --no-index -q
not ok 259 - existing tracked file in subdir a/ shown as ignored with --no-index --quiet
not ok 260 - existing tracked file in subdir a/ shown as ignored with --no-index -v
not ok 261 - existing tracked file in subdir a/ shown as ignored with --no-index -v -n
not ok 262 - existing tracked file in subdir a/ shown as ignored with --no-index -v --non-matching
not ok 263 - existing tracked file in subdir a/ shown as ignored with --no-index --verbose
not ok 264 - existing tracked file in subdir a/ shown as ignored with --no-index --verbose -n
not ok 265 - existing tracked file in subdir a/ shown as ignored with --no-index --verbose --non-matching
not ok 266 - existing untracked file in subdir a/ ignored
not ok 267 - existing untracked file in subdir a/ ignored with -q
not ok 268 - existing untracked file in subdir a/ ignored with --quiet
not ok 269 - existing untracked file in subdir a/ ignored with -v
not ok 270 - existing untracked file in subdir a/ ignored with -v -n
not ok 271 - existing untracked file in subdir a/ ignored with -v --non-matching
not ok 272 - existing untracked file in subdir a/ ignored with --verbose
not ok 273 - existing untracked file in subdir a/ ignored with --verbose -n
not ok 274 - existing untracked file in subdir a/ ignored with --verbose --non-matching
not ok 275 - existing untracked file in subdir a/ ignored with --no-index
not ok 276 - existing untracked file in subdir a/ ignored with --no-index -q
not ok 277 - existing untracked file in subdir a/ ignored with --no-index --quiet
not ok 278 - existing untracked file in subdir a/ ignored with --no-index -v
not ok 279 - existing untracked file in subdir a/ ignored with --no-index -v -n
not ok 280 - existing untracked file in subdir a/ ignored with --no-index -v --non-matching
not ok 281 - existing untracked file in subdir a/ ignored with --no-index --verbose
not ok 282 - existing untracked file in subdir a/ ignored with --no-index --verbose -n
not ok 283 - existing untracked file in subdir a/ ignored with --no-index --verbose --non-matching
not ok 284 - mix of file types in subdir a/
not ok 285 - mix of file types in subdir a/ with -v
not ok 286 - mix of file types in subdir a/ with -v -n
not ok 287 - mix of file types in subdir a/ with -v --non-matching
not ok 288 - mix of file types in subdir a/ with --verbose
not ok 289 - mix of file types in subdir a/ with --verbose -n
not ok 290 - mix of file types in subdir a/ with --verbose --non-matching
not ok 291 - mix of file types in subdir a/ with --no-index
not ok 292 - mix of file types in subdir a/ with --no-index -v
not ok 293 - mix of file types in subdir a/ with --no-index -v -n
not ok 294 - mix of file types in subdir a/ with --no-index -v --non-matching
not ok 295 - mix of file types in subdir a/ with --no-index --verbose
not ok 296 - mix of file types in subdir a/ with --no-index --verbose -n
not ok 297 - mix of file types in subdir a/ with --no-index --verbose --non-matching
not ok 298 - sub-directory local ignore
not ok 299 - sub-directory local ignore with --verbose
not ok 300 - local ignore inside a sub-directory
not ok 301 - local ignore inside a sub-directory with --verbose
not ok 302 - nested include
not ok 303 - nested include with -q
not ok 304 - nested include with --quiet
not ok 305 - nested include with -v
not ok 306 - nested include with -v -n
not ok 307 - nested include with -v --non-matching
not ok 308 - nested include with --verbose
not ok 309 - nested include with --verbose -n
not ok 310 - nested include with --verbose --non-matching
not ok 311 - ignored sub-directory
not ok 312 - ignored sub-directory with -q
not ok 313 - ignored sub-directory with --quiet
not ok 314 - ignored sub-directory with -v
not ok 315 - ignored sub-directory with -v -n
not ok 316 - ignored sub-directory with -v --non-matching
not ok 317 - ignored sub-directory with --verbose
not ok 318 - ignored sub-directory with --verbose -n
not ok 319 - ignored sub-directory with --verbose --non-matching
not ok 320 - multiple files inside ignored sub-directory
not ok 321 - multiple files inside ignored sub-directory with -v
not ok 322 - cd to ignored sub-directory
not ok 323 - cd to ignored sub-directory with -v
ok 324 - symlink
ok 325 - symlink with -q
ok 326 - symlink with --quiet
ok 327 - symlink with -v
not ok 328 - symlink with -v -n
not ok 329 - symlink with -v --non-matching
ok 330 - symlink with --verbose
not ok 331 - symlink with --verbose -n
not ok 332 - symlink with --verbose --non-matching
not ok 333 - beyond a symlink
not ok 334 - beyond a symlink with -q
not ok 335 - beyond a symlink with --quiet
not ok 336 - beyond a symlink with -v
not ok 337 - beyond a symlink with -v -n
not ok 338 - beyond a symlink with -v --non-matching
not ok 339 - beyond a symlink with --verbose
not ok 340 - beyond a symlink with --verbose -n
not ok 341 - beyond a symlink with --verbose --non-matching
not ok 342 - beyond a symlink from subdirectory
not ok 343 - beyond a symlink from subdirectory with -q
not ok 344 - beyond a symlink from subdirectory with --quiet
not ok 345 - beyond a symlink from subdirectory with -v
not ok 346 - beyond a symlink from subdirectory with -v -n
not ok 347 - beyond a symlink from subdirectory with -v --non-matching
not ok 348 - beyond a symlink from subdirectory with --verbose
not ok 349 - beyond a symlink from subdirectory with --verbose -n
not ok 350 - beyond a symlink from subdirectory with --verbose --non-matching
not ok 351 - submodule
not ok 352 - submodule with -q
not ok 353 - submodule with --quiet
not ok 354 - submodule with -v
not ok 355 - submodule with -v -n
not ok 356 - submodule with -v --non-matching
not ok 357 - submodule with --verbose
not ok 358 - submodule with --verbose -n
not ok 359 - submodule with --verbose --non-matching
not ok 360 - submodule from subdirectory
not ok 361 - submodule from subdirectory with -q
not ok 362 - submodule from subdirectory with --quiet
not ok 363 - submodule from subdirectory with -v
not ok 364 - submodule from subdirectory with -v -n
not ok 365 - submodule from subdirectory with -v --non-matching
not ok 366 - submodule from subdirectory with --verbose
not ok 367 - submodule from subdirectory with --verbose -n
not ok 368 - submodule from subdirectory with --verbose --non-matching
not ok 369 - global ignore not yet enabled
not ok 370 - global ignore
not ok 371 - global ignore with -v
not ok 372 - --stdin
not ok 373 - --stdin -q
not ok 374 - --stdin -v
not ok 375 - --stdin -z
not ok 376 - --stdin -z -q
not ok 377 - --stdin -z -v
not ok 378 - -z --stdin
not ok 379 - -z --stdin -q
not ok 380 - -z --stdin -v
not ok 381 - --stdin from subdirectory
not ok 382 - --stdin from subdirectory with -v
not ok 383 - --stdin from subdirectory with -v -n
not ok 384 - --stdin -z from subdirectory
not ok 385 - --stdin -z from subdirectory with -v
not ok 386 - -z --stdin from subdirectory
not ok 387 - -z --stdin from subdirectory with -v
not ok 388 - streaming support for --stdin
not ok 389 - existing file and directory
not ok 390 - existing directory and file
not ok 391 - trailing whitespace is ignored
not ok 392 - quoting allows trailing whitespace
not ok 393 - correct handling of backslashes
not ok 394 - info/exclude trumps core.excludesfile
ok 1 - basic ordering
ok 2 - mixed put and get
ok 3 - notice empty queue
ok 1 - Racy GIT trial #0 part A
ok 2 - Racy GIT trial #0 part B
ok 3 - Racy GIT trial #1 part A
ok 4 - Racy GIT trial #1 part B
ok 5 - Racy GIT trial #2 part A
ok 6 - Racy GIT trial #2 part B
ok 7 - Racy GIT trial #3 part A
ok 8 - Racy GIT trial #3 part B
ok 9 - Racy GIT trial #4 part A
ok 10 - Racy GIT trial #4 part B
ok 1 - hash functions
ok 2 - put
ok 3 - put (case insensitive)
ok 4 - replace
ok 5 - replace (case insensitive)
ok 6 - get
ok 7 - get (case insensitive)
ok 8 - add
ok 9 - add (case insensitive)
ok 10 - remove
ok 11 - remove (case insensitive)
ok 12 - iterate
ok 13 - iterate (case insensitive)
ok 14 - grow / shrink
ok 15 - string interning
ok 1 - setup
not ok 2 - basic help commands
not ok 3 - works for commands and guides by default
ok 4 - --exclude-guides does not work for guides
not ok 5 - --help does not work for guides
not ok 6 - git help
not ok 7 - git help -g
not ok 8 - generate builtin list
not ok 1 - setup
not ok 2 - safecrlf: autocrlf=input, all CRLF
not ok 3 - safecrlf: autocrlf=input, mixed LF/CRLF
not ok 4 - safecrlf: autocrlf=true, all LF
not ok 5 - safecrlf: autocrlf=true mixed LF/CRLF
not ok 6 - safecrlf: print warning only once
ok 7 - safecrlf: git diff demotes safecrlf=true to warn
ok 8 - safecrlf: no warning with safecrlf=false
not ok 9 - switch off autocrlf, safecrlf, reset HEAD
not ok 10 - update with autocrlf=input
not ok 11 - update with autocrlf=true
not ok 12 - checkout with autocrlf=true
not ok 13 - checkout with autocrlf=input
not ok 14 - apply patch (autocrlf=input)
not ok 15 - apply patch --cached (autocrlf=input)
not ok 16 - apply patch --index (autocrlf=input)
not ok 17 - apply patch (autocrlf=true)
not ok 18 - apply patch --cached (autocrlf=true)
not ok 19 - apply patch --index (autocrlf=true)
not ok 20 - .gitattributes says two is binary
ok 21 - .gitattributes says two is input
not ok 22 - .gitattributes says two and three are text
not ok 23 - in-tree .gitattributes (1)
not ok 24 - in-tree .gitattributes (2)
not ok 25 - in-tree .gitattributes (3)
not ok 26 - in-tree .gitattributes (4)
not ok 27 - checkout with existing .gitattributes
not ok 28 - checkout when deleting .gitattributes
ok 29 - invalid .gitattributes (must not crash)
not ok 30 - setting up for new autocrlf tests
not ok 31 - report no change after setting autocrlf
not ok 32 - files are clean after checkout
not ok 33 - LF only file gets CRLF with autocrlf
not ok 34 - Mixed file is still mixed with autocrlf
not ok 35 - CRLF only file has CRLF with autocrlf
not ok 36 - New CRLF file gets LF in repo
not ok 1 - setup
not ok 2 - check
not ok 3 - expanded_in_repo
not ok 4 - filter shell-escaped filenames
not ok 5 - required filter should filter data
ok 6 - required filter smudge failure
not ok 7 - required filter clean failure
ok 8 - filtering large input to small output should use little memory
not ok 9 - filter that does not read is fine
ok 10 # skip filter large file (missing EXPENSIVE)
not ok 11 - filter: clean empty file
not ok 12 - filter: smudge empty file
not ok 13 - disable filter with empty override
not ok 14 - diff does not reuse worktree files that need cleaning
not ok 15 - required process filter should filter data
not ok 16 - required process filter takes precedence
not ok 17 - required process filter should be used only for "clean" operation only
not ok 18 - required process filter should process multiple packets
not ok 19 - required process filter with clean error should fail
not ok 20 - process filter should restart after unexpected write failure
not ok 21 - process filter should not be restarted if it signals an error
not ok 22 - process filter abort stops processing of all further files
not ok 23 - invalid process filter must fail (and not hang!)
not ok 24 - delayed checkout in process filter
not ok 25 - missing file in delayed checkout
not ok 26 - invalid file in delayed checkout
ok 1 - setup
not ok 2 - diff -M
ok 1 - setup
not ok 2 - am
ok 1 - setup
not ok 2 - tar archive
not ok 3 - zip archive
ok 1 - setup
not ok 2 - renormalize CRLF in repo
not ok 1 - setup
not ok 2 - eol=lf puts LFs in normalized file
not ok 3 - eol=crlf puts CRLFs in normalized file
not ok 4 - autocrlf=true overrides eol=lf
not ok 5 - autocrlf=true overrides unset eol
ok 6 # skip eol native is crlf (missing NATIVE_CRLF)
not ok 1 - ls-files --eol -o Text/Binary
not ok 2 - setup master
not ok 3 - commit files empty attr
not ok 4 - commit files attr=auto
not ok 5 - commit files attr=text
not ok 6 - commit files attr=-text
not ok 7 - commit files attr=lf
not ok 8 - commit files attr=crlf
ok 9 - commit file with mixed EOL onto LF crlf=false attr=
ok 10 - commit file with mixed EOL onto CLRF attr= aeol= crlf=false
ok 11 - commit file with mixed EOL onto CRLF_mix_LF attr= aeol= crlf=false
ok 12 - commit file with mixed EOL onto LF_mix_cr attr= aeol= crlf=false 
ok 13 - commit file with mixed EOL onto CRLF_nul attr= aeol= crlf=false
not ok 14 - commit file with mixed EOL onto LF crlf=true attr=
ok 15 - commit file with mixed EOL onto CLRF attr= aeol= crlf=true
ok 16 - commit file with mixed EOL onto CRLF_mix_LF attr= aeol= crlf=true
not ok 17 - commit file with mixed EOL onto LF_mix_cr attr= aeol= crlf=true 
not ok 18 - commit file with mixed EOL onto CRLF_nul attr= aeol= crlf=true
not ok 19 - commit file with mixed EOL onto LF crlf=input attr=
ok 20 - commit file with mixed EOL onto CLRF attr= aeol= crlf=input
ok 21 - commit file with mixed EOL onto CRLF_mix_LF attr= aeol= crlf=input
not ok 22 - commit file with mixed EOL onto LF_mix_cr attr= aeol= crlf=input 
not ok 23 - commit file with mixed EOL onto CRLF_nul attr= aeol= crlf=input
not ok 24 - commit file with mixed EOL onto LF crlf=false attr=auto
ok 25 - commit file with mixed EOL onto CLRF attr=auto aeol= crlf=false
ok 26 - commit file with mixed EOL onto CRLF_mix_LF attr=auto aeol= crlf=false
not ok 27 - commit file with mixed EOL onto LF_mix_cr attr=auto aeol= crlf=false 
not ok 28 - commit file with mixed EOL onto CRLF_nul attr=auto aeol= crlf=false
not ok 29 - commit file with mixed EOL onto LF crlf=true attr=auto
ok 30 - commit file with mixed EOL onto CLRF attr=auto aeol= crlf=true
ok 31 - commit file with mixed EOL onto CRLF_mix_LF attr=auto aeol= crlf=true
not ok 32 - commit file with mixed EOL onto LF_mix_cr attr=auto aeol= crlf=true 
not ok 33 - commit file with mixed EOL onto CRLF_nul attr=auto aeol= crlf=true
not ok 34 - commit file with mixed EOL onto LF crlf=input attr=auto
ok 35 - commit file with mixed EOL onto CLRF attr=auto aeol= crlf=input
ok 36 - commit file with mixed EOL onto CRLF_mix_LF attr=auto aeol= crlf=input
not ok 37 - commit file with mixed EOL onto LF_mix_cr attr=auto aeol= crlf=input 
not ok 38 - commit file with mixed EOL onto CRLF_nul attr=auto aeol= crlf=input
ok 39 - commit NNO files crlf=false attr= LF
ok 40 - commit NNO files attr= aeol= crlf=false CRLF
ok 41 - commit NNO files attr= aeol= crlf=false CRLF_mix_LF
ok 42 - commit NNO files attr= aeol= crlf=false LF_mix_cr
ok 43 - commit NNO files attr= aeol= crlf=false CRLF_nul
not ok 44 - commit NNO files crlf=true attr= LF
ok 45 - commit NNO files attr= aeol= crlf=true CRLF
ok 46 - commit NNO files attr= aeol= crlf=true CRLF_mix_LF
ok 47 - commit NNO files attr= aeol= crlf=true LF_mix_cr
ok 48 - commit NNO files attr= aeol= crlf=true CRLF_nul
ok 49 - commit NNO files crlf=input attr= LF
ok 50 - commit NNO files attr= aeol= crlf=input CRLF
ok 51 - commit NNO files attr= aeol= crlf=input CRLF_mix_LF
ok 52 - commit NNO files attr= aeol= crlf=input LF_mix_cr
ok 53 - commit NNO files attr= aeol= crlf=input CRLF_nul
ok 54 - commit NNO files crlf=false attr=auto LF
ok 55 - commit NNO files attr=auto aeol= crlf=false CRLF
ok 56 - commit NNO files attr=auto aeol= crlf=false CRLF_mix_LF
ok 57 - commit NNO files attr=auto aeol= crlf=false LF_mix_cr
ok 58 - commit NNO files attr=auto aeol= crlf=false CRLF_nul
not ok 59 - commit NNO files crlf=true attr=auto LF
ok 60 - commit NNO files attr=auto aeol= crlf=true CRLF
ok 61 - commit NNO files attr=auto aeol= crlf=true CRLF_mix_LF
ok 62 - commit NNO files attr=auto aeol= crlf=true LF_mix_cr
ok 63 - commit NNO files attr=auto aeol= crlf=true CRLF_nul
ok 64 - commit NNO files crlf=input attr=auto LF
ok 65 - commit NNO files attr=auto aeol= crlf=input CRLF
ok 66 - commit NNO files attr=auto aeol= crlf=input CRLF_mix_LF
ok 67 - commit NNO files attr=auto aeol= crlf=input LF_mix_cr
ok 68 - commit NNO files attr=auto aeol= crlf=input CRLF_nul
ok 69 - commit NNO files crlf=true attr=-text LF
ok 70 - commit NNO files attr=-text aeol= crlf=true CRLF
ok 71 - commit NNO files attr=-text aeol= crlf=true CRLF_mix_LF
ok 72 - commit NNO files attr=-text aeol= crlf=true LF_mix_cr
ok 73 - commit NNO files attr=-text aeol= crlf=true CRLF_nul
ok 74 - commit NNO files crlf=true attr=-text LF
ok 75 - commit NNO files attr=-text aeol=lf crlf=true CRLF
ok 76 - commit NNO files attr=-text aeol=lf crlf=true CRLF_mix_LF
ok 77 - commit NNO files attr=-text aeol=lf crlf=true LF_mix_cr
ok 78 - commit NNO files attr=-text aeol=lf crlf=true CRLF_nul
ok 79 - commit NNO files crlf=true attr=-text LF
ok 80 - commit NNO files attr=-text aeol=crlf crlf=true CRLF
ok 81 - commit NNO files attr=-text aeol=crlf crlf=true CRLF_mix_LF
ok 82 - commit NNO files attr=-text aeol=crlf crlf=true LF_mix_cr
ok 83 - commit NNO files attr=-text aeol=crlf crlf=true CRLF_nul
ok 84 - commit NNO files crlf=true attr= LF
not ok 85 - commit NNO files attr= aeol=lf crlf=true CRLF
not ok 86 - commit NNO files attr= aeol=lf crlf=true CRLF_mix_LF
ok 87 - commit NNO files attr= aeol=lf crlf=true LF_mix_cr
not ok 88 - commit NNO files attr= aeol=lf crlf=true CRLF_nul
not ok 89 - commit NNO files crlf=true attr= LF
ok 90 - commit NNO files attr= aeol=crlf crlf=true CRLF
not ok 91 - commit NNO files attr= aeol=crlf crlf=true CRLF_mix_LF
not ok 92 - commit NNO files attr= aeol=crlf crlf=true LF_mix_cr
ok 93 - commit NNO files attr= aeol=crlf crlf=true CRLF_nul
ok 94 - commit NNO files crlf=true attr=auto LF
ok 95 - commit NNO files attr=auto aeol=lf crlf=true CRLF
ok 96 - commit NNO files attr=auto aeol=lf crlf=true CRLF_mix_LF
ok 97 - commit NNO files attr=auto aeol=lf crlf=true LF_mix_cr
ok 98 - commit NNO files attr=auto aeol=lf crlf=true CRLF_nul
not ok 99 - commit NNO files crlf=true attr=auto LF
ok 100 - commit NNO files attr=auto aeol=crlf crlf=true CRLF
ok 101 - commit NNO files attr=auto aeol=crlf crlf=true CRLF_mix_LF
ok 102 - commit NNO files attr=auto aeol=crlf crlf=true LF_mix_cr
ok 103 - commit NNO files attr=auto aeol=crlf crlf=true CRLF_nul
ok 104 - commit NNO files crlf=true attr=text LF
not ok 105 - commit NNO files attr=text aeol=lf crlf=true CRLF
not ok 106 - commit NNO files attr=text aeol=lf crlf=true CRLF_mix_LF
ok 107 - commit NNO files attr=text aeol=lf crlf=true LF_mix_cr
not ok 108 - commit NNO files attr=text aeol=lf crlf=true CRLF_nul
not ok 109 - commit NNO files crlf=true attr=text LF
ok 110 - commit NNO files attr=text aeol=crlf crlf=true CRLF
not ok 111 - commit NNO files attr=text aeol=crlf crlf=true CRLF_mix_LF
not ok 112 - commit NNO files attr=text aeol=crlf crlf=true LF_mix_cr
ok 113 - commit NNO files attr=text aeol=crlf crlf=true CRLF_nul
ok 114 - commit NNO files crlf=false attr=-text LF
ok 115 - commit NNO files attr=-text aeol= crlf=false CRLF
ok 116 - commit NNO files attr=-text aeol= crlf=false CRLF_mix_LF
ok 117 - commit NNO files attr=-text aeol= crlf=false LF_mix_cr
ok 118 - commit NNO files attr=-text aeol= crlf=false CRLF_nul
ok 119 - commit NNO files crlf=false attr=-text LF
ok 120 - commit NNO files attr=-text aeol=lf crlf=false CRLF
ok 121 - commit NNO files attr=-text aeol=lf crlf=false CRLF_mix_LF
ok 122 - commit NNO files attr=-text aeol=lf crlf=false LF_mix_cr
ok 123 - commit NNO files attr=-text aeol=lf crlf=false CRLF_nul
ok 124 - commit NNO files crlf=false attr=-text LF
ok 125 - commit NNO files attr=-text aeol=crlf crlf=false CRLF
ok 126 - commit NNO files attr=-text aeol=crlf crlf=false CRLF_mix_LF
ok 127 - commit NNO files attr=-text aeol=crlf crlf=false LF_mix_cr
ok 128 - commit NNO files attr=-text aeol=crlf crlf=false CRLF_nul
ok 129 - commit NNO files crlf=false attr= LF
not ok 130 - commit NNO files attr= aeol=lf crlf=false CRLF
not ok 131 - commit NNO files attr= aeol=lf crlf=false CRLF_mix_LF
ok 132 - commit NNO files attr= aeol=lf crlf=false LF_mix_cr
not ok 133 - commit NNO files attr= aeol=lf crlf=false CRLF_nul
not ok 134 - commit NNO files crlf=false attr= LF
ok 135 - commit NNO files attr= aeol=crlf crlf=false CRLF
not ok 136 - commit NNO files attr= aeol=crlf crlf=false CRLF_mix_LF
not ok 137 - commit NNO files attr= aeol=crlf crlf=false LF_mix_cr
ok 138 - commit NNO files attr= aeol=crlf crlf=false CRLF_nul
ok 139 - commit NNO files crlf=false attr=auto LF
ok 140 - commit NNO files attr=auto aeol=lf crlf=false CRLF
ok 141 - commit NNO files attr=auto aeol=lf crlf=false CRLF_mix_LF
ok 142 - commit NNO files attr=auto aeol=lf crlf=false LF_mix_cr
ok 143 - commit NNO files attr=auto aeol=lf crlf=false CRLF_nul
not ok 144 - commit NNO files crlf=false attr=auto LF
ok 145 - commit NNO files attr=auto aeol=crlf crlf=false CRLF
ok 146 - commit NNO files attr=auto aeol=crlf crlf=false CRLF_mix_LF
ok 147 - commit NNO files attr=auto aeol=crlf crlf=false LF_mix_cr
ok 148 - commit NNO files attr=auto aeol=crlf crlf=false CRLF_nul
ok 149 - commit NNO files crlf=false attr=text LF
not ok 150 - commit NNO files attr=text aeol=lf crlf=false CRLF
not ok 151 - commit NNO files attr=text aeol=lf crlf=false CRLF_mix_LF
ok 152 - commit NNO files attr=text aeol=lf crlf=false LF_mix_cr
not ok 153 - commit NNO files attr=text aeol=lf crlf=false CRLF_nul
not ok 154 - commit NNO files crlf=false attr=text LF
ok 155 - commit NNO files attr=text aeol=crlf crlf=false CRLF
not ok 156 - commit NNO files attr=text aeol=crlf crlf=false CRLF_mix_LF
not ok 157 - commit NNO files attr=text aeol=crlf crlf=false LF_mix_cr
ok 158 - commit NNO files attr=text aeol=crlf crlf=false CRLF_nul
ok 159 - commit NNO files crlf=input attr=-text LF
ok 160 - commit NNO files attr=-text aeol= crlf=input CRLF
ok 161 - commit NNO files attr=-text aeol= crlf=input CRLF_mix_LF
ok 162 - commit NNO files attr=-text aeol= crlf=input LF_mix_cr
ok 163 - commit NNO files attr=-text aeol= crlf=input CRLF_nul
ok 164 - commit NNO files crlf=input attr=-text LF
ok 165 - commit NNO files attr=-text aeol=lf crlf=input CRLF
ok 166 - commit NNO files attr=-text aeol=lf crlf=input CRLF_mix_LF
ok 167 - commit NNO files attr=-text aeol=lf crlf=input LF_mix_cr
ok 168 - commit NNO files attr=-text aeol=lf crlf=input CRLF_nul
ok 169 - commit NNO files crlf=input attr=-text LF
ok 170 - commit NNO files attr=-text aeol=crlf crlf=input CRLF
ok 171 - commit NNO files attr=-text aeol=crlf crlf=input CRLF_mix_LF
ok 172 - commit NNO files attr=-text aeol=crlf crlf=input LF_mix_cr
ok 173 - commit NNO files attr=-text aeol=crlf crlf=input CRLF_nul
ok 174 - commit NNO files crlf=input attr= LF
not ok 175 - commit NNO files attr= aeol=lf crlf=input CRLF
not ok 176 - commit NNO files attr= aeol=lf crlf=input CRLF_mix_LF
ok 177 - commit NNO files attr= aeol=lf crlf=input LF_mix_cr
not ok 178 - commit NNO files attr= aeol=lf crlf=input CRLF_nul
not ok 179 - commit NNO files crlf=input attr= LF
ok 180 - commit NNO files attr= aeol=crlf crlf=input CRLF
not ok 181 - commit NNO files attr= aeol=crlf crlf=input CRLF_mix_LF
not ok 182 - commit NNO files attr= aeol=crlf crlf=input LF_mix_cr
ok 183 - commit NNO files attr= aeol=crlf crlf=input CRLF_nul
ok 184 - commit NNO files crlf=input attr=auto LF
ok 185 - commit NNO files attr=auto aeol=lf crlf=input CRLF
ok 186 - commit NNO files attr=auto aeol=lf crlf=input CRLF_mix_LF
ok 187 - commit NNO files attr=auto aeol=lf crlf=input LF_mix_cr
ok 188 - commit NNO files attr=auto aeol=lf crlf=input CRLF_nul
not ok 189 - commit NNO files crlf=input attr=auto LF
ok 190 - commit NNO files attr=auto aeol=crlf crlf=input CRLF
ok 191 - commit NNO files attr=auto aeol=crlf crlf=input CRLF_mix_LF
ok 192 - commit NNO files attr=auto aeol=crlf crlf=input LF_mix_cr
ok 193 - commit NNO files attr=auto aeol=crlf crlf=input CRLF_nul
ok 194 - commit NNO files crlf=input attr=text LF
not ok 195 - commit NNO files attr=text aeol=lf crlf=input CRLF
not ok 196 - commit NNO files attr=text aeol=lf crlf=input CRLF_mix_LF
ok 197 - commit NNO files attr=text aeol=lf crlf=input LF_mix_cr
not ok 198 - commit NNO files attr=text aeol=lf crlf=input CRLF_nul
not ok 199 - commit NNO files crlf=input attr=text LF
ok 200 - commit NNO files attr=text aeol=crlf crlf=input CRLF
not ok 201 - commit NNO files attr=text aeol=crlf crlf=input CRLF_mix_LF
not ok 202 - commit NNO files attr=text aeol=crlf crlf=input LF_mix_cr
ok 203 - commit NNO files attr=text aeol=crlf crlf=input CRLF_nul
ok 204 - commit NNO files crlf=false attr=text LF
not ok 205 - commit NNO files attr=text aeol= crlf=false CRLF
not ok 206 - commit NNO files attr=text aeol= crlf=false CRLF_mix_LF
ok 207 - commit NNO files attr=text aeol= crlf=false LF_mix_cr
not ok 208 - commit NNO files attr=text aeol= crlf=false CRLF_nul
not ok 209 - commit NNO files crlf=true attr=text LF
ok 210 - commit NNO files attr=text aeol= crlf=true CRLF
not ok 211 - commit NNO files attr=text aeol= crlf=true CRLF_mix_LF
not ok 212 - commit NNO files attr=text aeol= crlf=true LF_mix_cr
ok 213 - commit NNO files attr=text aeol= crlf=true CRLF_nul
ok 214 - commit NNO files crlf=input attr=text LF
not ok 215 - commit NNO files attr=text aeol= crlf=input CRLF
not ok 216 - commit NNO files attr=text aeol= crlf=input CRLF_mix_LF
ok 217 - commit NNO files attr=text aeol= crlf=input LF_mix_cr
not ok 218 - commit NNO files attr=text aeol= crlf=input CRLF_nul
not ok 219 - commit NNO and cleanup
not ok 220 - commit empty gitattribues
not ok 221 - commit text=auto
not ok 222 - commit text
not ok 223 - commit -text
not ok 224 - compare_files LF NNO_attr__aeol__true_LF.txt
not ok 225 - compare_files CRLF NNO_attr__aeol__true_CRLF.txt
not ok 226 - compare_files CRLF_mix_LF NNO_attr__aeol__true_CRLF_mix_LF.txt
not ok 227 - compare_files LF_mix_CR NNO_attr__aeol__true_LF_mix_CR.txt
not ok 228 - compare_files CRLF_nul NNO_attr__aeol__true_CRLF_nul.txt
not ok 229 - compare_files LF NNO_attr_-text_aeol__true_LF.txt
not ok 230 - compare_files CRLF NNO_attr_-text_aeol__true_CRLF.txt
not ok 231 - compare_files CRLF_mix_LF NNO_attr_-text_aeol__true_CRLF_mix_LF.txt
not ok 232 - compare_files LF_mix_CR NNO_attr_-text_aeol__true_LF_mix_CR.txt
not ok 233 - compare_files CRLF_nul NNO_attr_-text_aeol__true_CRLF_nul.txt
not ok 234 - compare_files LF NNO_attr_-text_aeol_lf_true_LF.txt
not ok 235 - compare_files CRLF NNO_attr_-text_aeol_lf_true_CRLF.txt
not ok 236 - compare_files CRLF_mix_LF NNO_attr_-text_aeol_lf_true_CRLF_mix_LF.txt
not ok 237 - compare_files LF_mix_CR NNO_attr_-text_aeol_lf_true_LF_mix_CR.txt
not ok 238 - compare_files CRLF_nul NNO_attr_-text_aeol_lf_true_CRLF_nul.txt
not ok 239 - compare_files LF NNO_attr_-text_aeol_crlf_true_LF.txt
not ok 240 - compare_files CRLF NNO_attr_-text_aeol_crlf_true_CRLF.txt
not ok 241 - compare_files CRLF_mix_LF NNO_attr_-text_aeol_crlf_true_CRLF_mix_LF.txt
not ok 242 - compare_files LF_mix_CR NNO_attr_-text_aeol_crlf_true_LF_mix_CR.txt
not ok 243 - compare_files CRLF_nul NNO_attr_-text_aeol_crlf_true_CRLF_nul.txt
not ok 244 - compare_files LF NNO_attr_auto_aeol__true_LF.txt
not ok 245 - compare_files CRLF NNO_attr_auto_aeol__true_CRLF.txt
not ok 246 - compare_files CRLF_mix_LF NNO_attr_auto_aeol__true_CRLF_mix_LF.txt
not ok 247 - compare_files LF_mix_CR NNO_attr_auto_aeol__true_LF_mix_CR.txt
not ok 248 - compare_files CRLF_nul NNO_attr_auto_aeol__true_CRLF_nul.txt
not ok 249 - compare_files LF NNO_attr_auto_aeol_lf_true_LF.txt
not ok 250 - compare_files CRLF NNO_attr_auto_aeol_lf_true_CRLF.txt
not ok 251 - compare_files CRLF_mix_LF NNO_attr_auto_aeol_lf_true_CRLF_mix_LF.txt
not ok 252 - compare_files LF_mix_CR NNO_attr_auto_aeol_lf_true_LF_mix_CR.txt
not ok 253 - compare_files CRLF_nul NNO_attr_auto_aeol_lf_true_CRLF_nul.txt
not ok 254 - compare_files LF NNO_attr_auto_aeol_crlf_true_LF.txt
not ok 255 - compare_files CRLF NNO_attr_auto_aeol_crlf_true_CRLF.txt
not ok 256 - compare_files CRLF_mix_LF NNO_attr_auto_aeol_crlf_true_CRLF_mix_LF.txt
not ok 257 - compare_files LF_mix_CR NNO_attr_auto_aeol_crlf_true_LF_mix_CR.txt
not ok 258 - compare_files CRLF_nul NNO_attr_auto_aeol_crlf_true_CRLF_nul.txt
not ok 259 - compare_files LF NNO_attr_text_aeol__true_LF.txt
not ok 260 - compare_files LF NNO_attr_text_aeol__true_CRLF.txt
not ok 261 - compare_files LF NNO_attr_text_aeol__true_CRLF_mix_LF.txt
not ok 262 - compare_files LF_mix_CR NNO_attr_text_aeol__true_LF_mix_CR.txt
not ok 263 - compare_files LF_nul NNO_attr_text_aeol__true_CRLF_nul.txt
not ok 264 - compare_files LF NNO_attr_text_aeol_lf_true_LF.txt
not ok 265 - compare_files LF NNO_attr_text_aeol_lf_true_CRLF.txt
not ok 266 - compare_files LF NNO_attr_text_aeol_lf_true_CRLF_mix_LF.txt
not ok 267 - compare_files LF_mix_CR NNO_attr_text_aeol_lf_true_LF_mix_CR.txt
not ok 268 - compare_files LF_nul NNO_attr_text_aeol_lf_true_CRLF_nul.txt
not ok 269 - compare_files LF NNO_attr_text_aeol_crlf_true_LF.txt
not ok 270 - compare_files LF NNO_attr_text_aeol_crlf_true_CRLF.txt
not ok 271 - compare_files LF NNO_attr_text_aeol_crlf_true_CRLF_mix_LF.txt
not ok 272 - compare_files LF_mix_CR NNO_attr_text_aeol_crlf_true_LF_mix_CR.txt
not ok 273 - compare_files LF_nul NNO_attr_text_aeol_crlf_true_CRLF_nul.txt
not ok 274 - compare_files LF NNO_attr__aeol__false_LF.txt
not ok 275 - compare_files CRLF NNO_attr__aeol__false_CRLF.txt
not ok 276 - compare_files CRLF_mix_LF NNO_attr__aeol__false_CRLF_mix_LF.txt
not ok 277 - compare_files LF_mix_CR NNO_attr__aeol__false_LF_mix_CR.txt
not ok 278 - compare_files CRLF_nul NNO_attr__aeol__false_CRLF_nul.txt
not ok 279 - compare_files LF NNO_attr_-text_aeol__false_LF.txt
not ok 280 - compare_files CRLF NNO_attr_-text_aeol__false_CRLF.txt
not ok 281 - compare_files CRLF_mix_LF NNO_attr_-text_aeol__false_CRLF_mix_LF.txt
not ok 282 - compare_files LF_mix_CR NNO_attr_-text_aeol__false_LF_mix_CR.txt
not ok 283 - compare_files CRLF_nul NNO_attr_-text_aeol__false_CRLF_nul.txt
not ok 284 - compare_files LF NNO_attr_-text_aeol_lf_false_LF.txt
not ok 285 - compare_files CRLF NNO_attr_-text_aeol_lf_false_CRLF.txt
not ok 286 - compare_files CRLF_mix_LF NNO_attr_-text_aeol_lf_false_CRLF_mix_LF.txt
not ok 287 - compare_files LF_mix_CR NNO_attr_-text_aeol_lf_false_LF_mix_CR.txt
not ok 288 - compare_files CRLF_nul NNO_attr_-text_aeol_lf_false_CRLF_nul.txt
not ok 289 - compare_files LF NNO_attr_-text_aeol_crlf_false_LF.txt
not ok 290 - compare_files CRLF NNO_attr_-text_aeol_crlf_false_CRLF.txt
not ok 291 - compare_files CRLF_mix_LF NNO_attr_-text_aeol_crlf_false_CRLF_mix_LF.txt
not ok 292 - compare_files LF_mix_CR NNO_attr_-text_aeol_crlf_false_LF_mix_CR.txt
not ok 293 - compare_files CRLF_nul NNO_attr_-text_aeol_crlf_false_CRLF_nul.txt
not ok 294 - compare_files LF NNO_attr_auto_aeol__false_LF.txt
not ok 295 - compare_files CRLF NNO_attr_auto_aeol__false_CRLF.txt
not ok 296 - compare_files CRLF_mix_LF NNO_attr_auto_aeol__false_CRLF_mix_LF.txt
not ok 297 - compare_files LF_mix_CR NNO_attr_auto_aeol__false_LF_mix_CR.txt
not ok 298 - compare_files CRLF_nul NNO_attr_auto_aeol__false_CRLF_nul.txt
not ok 299 - compare_files LF NNO_attr_auto_aeol_lf_false_LF.txt
not ok 300 - compare_files CRLF NNO_attr_auto_aeol_lf_false_CRLF.txt
not ok 301 - compare_files CRLF_mix_LF NNO_attr_auto_aeol_lf_false_CRLF_mix_LF.txt
not ok 302 - compare_files LF_mix_CR NNO_attr_auto_aeol_lf_false_LF_mix_CR.txt
not ok 303 - compare_files CRLF_nul NNO_attr_auto_aeol_lf_false_CRLF_nul.txt
not ok 304 - compare_files LF NNO_attr_auto_aeol_crlf_false_LF.txt
not ok 305 - compare_files CRLF NNO_attr_auto_aeol_crlf_false_CRLF.txt
not ok 306 - compare_files CRLF_mix_LF NNO_attr_auto_aeol_crlf_false_CRLF_mix_LF.txt
not ok 307 - compare_files LF_mix_CR NNO_attr_auto_aeol_crlf_false_LF_mix_CR.txt
not ok 308 - compare_files CRLF_nul NNO_attr_auto_aeol_crlf_false_CRLF_nul.txt
not ok 309 - compare_files LF NNO_attr_text_aeol__false_LF.txt
not ok 310 - compare_files LF NNO_attr_text_aeol__false_CRLF.txt
not ok 311 - compare_files LF NNO_attr_text_aeol__false_CRLF_mix_LF.txt
not ok 312 - compare_files LF_mix_CR NNO_attr_text_aeol__false_LF_mix_CR.txt
not ok 313 - compare_files LF_nul NNO_attr_text_aeol__false_CRLF_nul.txt
not ok 314 - compare_files LF NNO_attr_text_aeol_lf_false_LF.txt
not ok 315 - compare_files LF NNO_attr_text_aeol_lf_false_CRLF.txt
not ok 316 - compare_files LF NNO_attr_text_aeol_lf_false_CRLF_mix_LF.txt
not ok 317 - compare_files LF_mix_CR NNO_attr_text_aeol_lf_false_LF_mix_CR.txt
not ok 318 - compare_files LF_nul NNO_attr_text_aeol_lf_false_CRLF_nul.txt
not ok 319 - compare_files LF NNO_attr_text_aeol_crlf_false_LF.txt
not ok 320 - compare_files LF NNO_attr_text_aeol_crlf_false_CRLF.txt
not ok 321 - compare_files LF NNO_attr_text_aeol_crlf_false_CRLF_mix_LF.txt
not ok 322 - compare_files LF_mix_CR NNO_attr_text_aeol_crlf_false_LF_mix_CR.txt
not ok 323 - compare_files LF_nul NNO_attr_text_aeol_crlf_false_CRLF_nul.txt
not ok 324 - compare_files LF NNO_attr__aeol__input_LF.txt
not ok 325 - compare_files CRLF NNO_attr__aeol__input_CRLF.txt
not ok 326 - compare_files CRLF_mix_LF NNO_attr__aeol__input_CRLF_mix_LF.txt
not ok 327 - compare_files LF_mix_CR NNO_attr__aeol__input_LF_mix_CR.txt
not ok 328 - compare_files CRLF_nul NNO_attr__aeol__input_CRLF_nul.txt
not ok 329 - compare_files LF NNO_attr_-text_aeol__input_LF.txt
not ok 330 - compare_files CRLF NNO_attr_-text_aeol__input_CRLF.txt
not ok 331 - compare_files CRLF_mix_LF NNO_attr_-text_aeol__input_CRLF_mix_LF.txt
not ok 332 - compare_files LF_mix_CR NNO_attr_-text_aeol__input_LF_mix_CR.txt
not ok 333 - compare_files CRLF_nul NNO_attr_-text_aeol__input_CRLF_nul.txt
not ok 334 - compare_files LF NNO_attr_-text_aeol_lf_input_LF.txt
not ok 335 - compare_files CRLF NNO_attr_-text_aeol_lf_input_CRLF.txt
not ok 336 - compare_files CRLF_mix_LF NNO_attr_-text_aeol_lf_input_CRLF_mix_LF.txt
not ok 337 - compare_files LF_mix_CR NNO_attr_-text_aeol_lf_input_LF_mix_CR.txt
not ok 338 - compare_files CRLF_nul NNO_attr_-text_aeol_lf_input_CRLF_nul.txt
not ok 339 - compare_files LF NNO_attr_-text_aeol_crlf_input_LF.txt
not ok 340 - compare_files CRLF NNO_attr_-text_aeol_crlf_input_CRLF.txt
not ok 341 - compare_files CRLF_mix_LF NNO_attr_-text_aeol_crlf_input_CRLF_mix_LF.txt
not ok 342 - compare_files LF_mix_CR NNO_attr_-text_aeol_crlf_input_LF_mix_CR.txt
not ok 343 - compare_files CRLF_nul NNO_attr_-text_aeol_crlf_input_CRLF_nul.txt
not ok 344 - compare_files LF NNO_attr_auto_aeol__input_LF.txt
not ok 345 - compare_files CRLF NNO_attr_auto_aeol__input_CRLF.txt
not ok 346 - compare_files CRLF_mix_LF NNO_attr_auto_aeol__input_CRLF_mix_LF.txt
not ok 347 - compare_files LF_mix_CR NNO_attr_auto_aeol__input_LF_mix_CR.txt
not ok 348 - compare_files CRLF_nul NNO_attr_auto_aeol__input_CRLF_nul.txt
not ok 349 - compare_files LF NNO_attr_auto_aeol_lf_input_LF.txt
not ok 350 - compare_files CRLF NNO_attr_auto_aeol_lf_input_CRLF.txt
not ok 351 - compare_files CRLF_mix_LF NNO_attr_auto_aeol_lf_input_CRLF_mix_LF.txt
not ok 352 - compare_files LF_mix_CR NNO_attr_auto_aeol_lf_input_LF_mix_CR.txt
not ok 353 - compare_files CRLF_nul NNO_attr_auto_aeol_lf_input_CRLF_nul.txt
not ok 354 - compare_files LF NNO_attr_auto_aeol_crlf_input_LF.txt
not ok 355 - compare_files CRLF NNO_attr_auto_aeol_crlf_input_CRLF.txt
not ok 356 - compare_files CRLF_mix_LF NNO_attr_auto_aeol_crlf_input_CRLF_mix_LF.txt
not ok 357 - compare_files LF_mix_CR NNO_attr_auto_aeol_crlf_input_LF_mix_CR.txt
not ok 358 - compare_files CRLF_nul NNO_attr_auto_aeol_crlf_input_CRLF_nul.txt
not ok 359 - compare_files LF NNO_attr_text_aeol__input_LF.txt
not ok 360 - compare_files LF NNO_attr_text_aeol__input_CRLF.txt
not ok 361 - compare_files LF NNO_attr_text_aeol__input_CRLF_mix_LF.txt
not ok 362 - compare_files LF_mix_CR NNO_attr_text_aeol__input_LF_mix_CR.txt
not ok 363 - compare_files LF_nul NNO_attr_text_aeol__input_CRLF_nul.txt
not ok 364 - compare_files LF NNO_attr_text_aeol_lf_input_LF.txt
not ok 365 - compare_files LF NNO_attr_text_aeol_lf_input_CRLF.txt
not ok 366 - compare_files LF NNO_attr_text_aeol_lf_input_CRLF_mix_LF.txt
not ok 367 - compare_files LF_mix_CR NNO_attr_text_aeol_lf_input_LF_mix_CR.txt
not ok 368 - compare_files LF_nul NNO_attr_text_aeol_lf_input_CRLF_nul.txt
not ok 369 - compare_files LF NNO_attr_text_aeol_crlf_input_LF.txt
not ok 370 - compare_files LF NNO_attr_text_aeol_crlf_input_CRLF.txt
not ok 371 - compare_files LF NNO_attr_text_aeol_crlf_input_CRLF_mix_LF.txt
not ok 372 - compare_files LF_mix_CR NNO_attr_text_aeol_crlf_input_LF_mix_CR.txt
not ok 373 - compare_files LF_nul NNO_attr_text_aeol_crlf_input_CRLF_nul.txt
not ok 374 - ls-files --eol attr=-text  aeol= core.autocrlf=true core.eol=lf
not ok 375 - checkout attr=-text  aeol= core.autocrlf=true core.eol=lf file=LF
not ok 376 - checkout attr=-text  aeol= core.autocrlf=true core.eol=lf file=CRLF
not ok 377 - checkout attr=-text  aeol= core.autocrlf=true core.eol=lf file=CRLF_mix_LF
not ok 378 - checkout attr=-text  aeol= core.autocrlf=true core.eol=lf file=LF_mix_CR
not ok 379 - checkout attr=-text  aeol= core.autocrlf=true core.eol=lf file=LF_nul
not ok 380 - ls-files --eol attr=-text  aeol=lf core.autocrlf=true core.eol=lf
not ok 381 - checkout attr=-text  aeol=lf core.autocrlf=true core.eol=lf file=LF
not ok 382 - checkout attr=-text  aeol=lf core.autocrlf=true core.eol=lf file=CRLF
not ok 383 - checkout attr=-text  aeol=lf core.autocrlf=true core.eol=lf file=CRLF_mix_LF
not ok 384 - checkout attr=-text  aeol=lf core.autocrlf=true core.eol=lf file=LF_mix_CR
not ok 385 - checkout attr=-text  aeol=lf core.autocrlf=true core.eol=lf file=LF_nul
not ok 386 - ls-files --eol attr=-text  aeol=crlf core.autocrlf=true core.eol=lf
not ok 387 - checkout attr=-text  aeol=crlf core.autocrlf=true core.eol=lf file=LF
not ok 388 - checkout attr=-text  aeol=crlf core.autocrlf=true core.eol=lf file=CRLF
not ok 389 - checkout attr=-text  aeol=crlf core.autocrlf=true core.eol=lf file=CRLF_mix_LF
not ok 390 - checkout attr=-text  aeol=crlf core.autocrlf=true core.eol=lf file=LF_mix_CR
not ok 391 - checkout attr=-text  aeol=crlf core.autocrlf=true core.eol=lf file=LF_nul
not ok 392 - ls-files --eol attr=text  aeol=lf core.autocrlf=true core.eol=lf
not ok 393 - checkout attr=text  aeol=lf core.autocrlf=true core.eol=lf file=LF
not ok 394 - checkout attr=text  aeol=lf core.autocrlf=true core.eol=lf file=CRLF
not ok 395 - checkout attr=text  aeol=lf core.autocrlf=true core.eol=lf file=CRLF_mix_LF
not ok 396 - checkout attr=text  aeol=lf core.autocrlf=true core.eol=lf file=LF_mix_CR
not ok 397 - checkout attr=text  aeol=lf core.autocrlf=true core.eol=lf file=LF_nul
not ok 398 - ls-files --eol attr=text  aeol=crlf core.autocrlf=true core.eol=lf
not ok 399 - checkout attr=text  aeol=crlf core.autocrlf=true core.eol=lf file=LF
not ok 400 - checkout attr=text  aeol=crlf core.autocrlf=true core.eol=lf file=CRLF
not ok 401 - checkout attr=text  aeol=crlf core.autocrlf=true core.eol=lf file=CRLF_mix_LF
not ok 402 - checkout attr=text  aeol=crlf core.autocrlf=true core.eol=lf file=LF_mix_CR
not ok 403 - checkout attr=text  aeol=crlf core.autocrlf=true core.eol=lf file=LF_nul
not ok 404 - ls-files --eol attr=auto  aeol=lf core.autocrlf=true core.eol=lf
not ok 405 - checkout attr=auto  aeol=lf core.autocrlf=true core.eol=lf file=LF
not ok 406 - checkout attr=auto  aeol=lf core.autocrlf=true core.eol=lf file=CRLF
not ok 407 - checkout attr=auto  aeol=lf core.autocrlf=true core.eol=lf file=CRLF_mix_LF
not ok 408 - checkout attr=auto  aeol=lf core.autocrlf=true core.eol=lf file=LF_mix_CR
not ok 409 - checkout attr=auto  aeol=lf core.autocrlf=true core.eol=lf file=LF_nul
not ok 410 - ls-files --eol attr=auto  aeol=crlf core.autocrlf=true core.eol=lf
not ok 411 - checkout attr=auto  aeol=crlf core.autocrlf=true core.eol=lf file=LF
not ok 412 - checkout attr=auto  aeol=crlf core.autocrlf=true core.eol=lf file=CRLF
not ok 413 - checkout attr=auto  aeol=crlf core.autocrlf=true core.eol=lf file=CRLF_mix_LF
not ok 414 - checkout attr=auto  aeol=crlf core.autocrlf=true core.eol=lf file=LF_mix_CR
not ok 415 - checkout attr=auto  aeol=crlf core.autocrlf=true core.eol=lf file=LF_nul
not ok 416 - ls-files --eol attr=-text  aeol= core.autocrlf=false core.eol=lf
not ok 417 - checkout attr=-text  aeol= core.autocrlf=false core.eol=lf file=LF
not ok 418 - checkout attr=-text  aeol= core.autocrlf=false core.eol=lf file=CRLF
not ok 419 - checkout attr=-text  aeol= core.autocrlf=false core.eol=lf file=CRLF_mix_LF
not ok 420 - checkout attr=-text  aeol= core.autocrlf=false core.eol=lf file=LF_mix_CR
not ok 421 - checkout attr=-text  aeol= core.autocrlf=false core.eol=lf file=LF_nul
not ok 422 - ls-files --eol attr=-text  aeol=lf core.autocrlf=false core.eol=lf
not ok 423 - checkout attr=-text  aeol=lf core.autocrlf=false core.eol=lf file=LF
not ok 424 - checkout attr=-text  aeol=lf core.autocrlf=false core.eol=lf file=CRLF
not ok 425 - checkout attr=-text  aeol=lf core.autocrlf=false core.eol=lf file=CRLF_mix_LF
not ok 426 - checkout attr=-text  aeol=lf core.autocrlf=false core.eol=lf file=LF_mix_CR
not ok 427 - checkout attr=-text  aeol=lf core.autocrlf=false core.eol=lf file=LF_nul
not ok 428 - ls-files --eol attr=-text  aeol=crlf core.autocrlf=false core.eol=lf
not ok 429 - checkout attr=-text  aeol=crlf core.autocrlf=false core.eol=lf file=LF
not ok 430 - checkout attr=-text  aeol=crlf core.autocrlf=false core.eol=lf file=CRLF
not ok 431 - checkout attr=-text  aeol=crlf core.autocrlf=false core.eol=lf file=CRLF_mix_LF
not ok 432 - checkout attr=-text  aeol=crlf core.autocrlf=false core.eol=lf file=LF_mix_CR
not ok 433 - checkout attr=-text  aeol=crlf core.autocrlf=false core.eol=lf file=LF_nul
not ok 434 - ls-files --eol attr=text  aeol=lf core.autocrlf=false core.eol=lf
not ok 435 - checkout attr=text  aeol=lf core.autocrlf=false core.eol=lf file=LF
not ok 436 - checkout attr=text  aeol=lf core.autocrlf=false core.eol=lf file=CRLF
not ok 437 - checkout attr=text  aeol=lf core.autocrlf=false core.eol=lf file=CRLF_mix_LF
not ok 438 - checkout attr=text  aeol=lf core.autocrlf=false core.eol=lf file=LF_mix_CR
not ok 439 - checkout attr=text  aeol=lf core.autocrlf=false core.eol=lf file=LF_nul
not ok 440 - ls-files --eol attr=text  aeol=crlf core.autocrlf=false core.eol=lf
not ok 441 - checkout attr=text  aeol=crlf core.autocrlf=false core.eol=lf file=LF
not ok 442 - checkout attr=text  aeol=crlf core.autocrlf=false core.eol=lf file=CRLF
not ok 443 - checkout attr=text  aeol=crlf core.autocrlf=false core.eol=lf file=CRLF_mix_LF
not ok 444 - checkout attr=text  aeol=crlf core.autocrlf=false core.eol=lf file=LF_mix_CR
not ok 445 - checkout attr=text  aeol=crlf core.autocrlf=false core.eol=lf file=LF_nul
not ok 446 - ls-files --eol attr=auto  aeol=lf core.autocrlf=false core.eol=lf
not ok 447 - checkout attr=auto  aeol=lf core.autocrlf=false core.eol=lf file=LF
not ok 448 - checkout attr=auto  aeol=lf core.autocrlf=false core.eol=lf file=CRLF
not ok 449 - checkout attr=auto  aeol=lf core.autocrlf=false core.eol=lf file=CRLF_mix_LF
not ok 450 - checkout attr=auto  aeol=lf core.autocrlf=false core.eol=lf file=LF_mix_CR
not ok 451 - checkout attr=auto  aeol=lf core.autocrlf=false core.eol=lf file=LF_nul
not ok 452 - ls-files --eol attr=auto  aeol=crlf core.autocrlf=false core.eol=lf
not ok 453 - checkout attr=auto  aeol=crlf core.autocrlf=false core.eol=lf file=LF
not ok 454 - checkout attr=auto  aeol=crlf core.autocrlf=false core.eol=lf file=CRLF
not ok 455 - checkout attr=auto  aeol=crlf core.autocrlf=false core.eol=lf file=CRLF_mix_LF
not ok 456 - checkout attr=auto  aeol=crlf core.autocrlf=false core.eol=lf file=LF_mix_CR
not ok 457 - checkout attr=auto  aeol=crlf core.autocrlf=false core.eol=lf file=LF_nul
not ok 458 - ls-files --eol attr=-text  aeol= core.autocrlf=input core.eol=lf
not ok 459 - checkout attr=-text  aeol= core.autocrlf=input core.eol=lf file=LF
not ok 460 - checkout attr=-text  aeol= core.autocrlf=input core.eol=lf file=CRLF
not ok 461 - checkout attr=-text  aeol= core.autocrlf=input core.eol=lf file=CRLF_mix_LF
not ok 462 - checkout attr=-text  aeol= core.autocrlf=input core.eol=lf file=LF_mix_CR
not ok 463 - checkout attr=-text  aeol= core.autocrlf=input core.eol=lf file=LF_nul
not ok 464 - ls-files --eol attr=-text  aeol=lf core.autocrlf=input core.eol=lf
not ok 465 - checkout attr=-text  aeol=lf core.autocrlf=input core.eol=lf file=LF
not ok 466 - checkout attr=-text  aeol=lf core.autocrlf=input core.eol=lf file=CRLF
not ok 467 - checkout attr=-text  aeol=lf core.autocrlf=input core.eol=lf file=CRLF_mix_LF
not ok 468 - checkout attr=-text  aeol=lf core.autocrlf=input core.eol=lf file=LF_mix_CR
not ok 469 - checkout attr=-text  aeol=lf core.autocrlf=input core.eol=lf file=LF_nul
not ok 470 - ls-files --eol attr=-text  aeol=crlf core.autocrlf=input core.eol=lf
not ok 471 - checkout attr=-text  aeol=crlf core.autocrlf=input core.eol=lf file=LF
not ok 472 - checkout attr=-text  aeol=crlf core.autocrlf=input core.eol=lf file=CRLF
not ok 473 - checkout attr=-text  aeol=crlf core.autocrlf=input core.eol=lf file=CRLF_mix_LF
not ok 474 - checkout attr=-text  aeol=crlf core.autocrlf=input core.eol=lf file=LF_mix_CR
not ok 475 - checkout attr=-text  aeol=crlf core.autocrlf=input core.eol=lf file=LF_nul
not ok 476 - ls-files --eol attr=text  aeol=lf core.autocrlf=input core.eol=lf
not ok 477 - checkout attr=text  aeol=lf core.autocrlf=input core.eol=lf file=LF
not ok 478 - checkout attr=text  aeol=lf core.autocrlf=input core.eol=lf file=CRLF
not ok 479 - checkout attr=text  aeol=lf core.autocrlf=input core.eol=lf file=CRLF_mix_LF
not ok 480 - checkout attr=text  aeol=lf core.autocrlf=input core.eol=lf file=LF_mix_CR
not ok 481 - checkout attr=text  aeol=lf core.autocrlf=input core.eol=lf file=LF_nul
not ok 482 - ls-files --eol attr=text  aeol=crlf core.autocrlf=input core.eol=lf
not ok 483 - checkout attr=text  aeol=crlf core.autocrlf=input core.eol=lf file=LF
not ok 484 - checkout attr=text  aeol=crlf core.autocrlf=input core.eol=lf file=CRLF
not ok 485 - checkout attr=text  aeol=crlf core.autocrlf=input core.eol=lf file=CRLF_mix_LF
not ok 486 - checkout attr=text  aeol=crlf core.autocrlf=input core.eol=lf file=LF_mix_CR
not ok 487 - checkout attr=text  aeol=crlf core.autocrlf=input core.eol=lf file=LF_nul
not ok 488 - ls-files --eol attr=auto  aeol=lf core.autocrlf=input core.eol=lf
not ok 489 - checkout attr=auto  aeol=lf core.autocrlf=input core.eol=lf file=LF
not ok 490 - checkout attr=auto  aeol=lf core.autocrlf=input core.eol=lf file=CRLF
not ok 491 - checkout attr=auto  aeol=lf core.autocrlf=input core.eol=lf file=CRLF_mix_LF
not ok 492 - checkout attr=auto  aeol=lf core.autocrlf=input core.eol=lf file=LF_mix_CR
not ok 493 - checkout attr=auto  aeol=lf core.autocrlf=input core.eol=lf file=LF_nul
not ok 494 - ls-files --eol attr=auto  aeol=crlf core.autocrlf=input core.eol=lf
not ok 495 - checkout attr=auto  aeol=crlf core.autocrlf=input core.eol=lf file=LF
not ok 496 - checkout attr=auto  aeol=crlf core.autocrlf=input core.eol=lf file=CRLF
not ok 497 - checkout attr=auto  aeol=crlf core.autocrlf=input core.eol=lf file=CRLF_mix_LF
not ok 498 - checkout attr=auto  aeol=crlf core.autocrlf=input core.eol=lf file=LF_mix_CR
not ok 499 - checkout attr=auto  aeol=crlf core.autocrlf=input core.eol=lf file=LF_nul
not ok 500 - ls-files --eol attr=  aeol= core.autocrlf=false core.eol=lf
not ok 501 - checkout attr=  aeol= core.autocrlf=false core.eol=lf file=LF
not ok 502 - checkout attr=  aeol= core.autocrlf=false core.eol=lf file=CRLF
not ok 503 - checkout attr=  aeol= core.autocrlf=false core.eol=lf file=CRLF_mix_LF
not ok 504 - checkout attr=  aeol= core.autocrlf=false core.eol=lf file=LF_mix_CR
not ok 505 - checkout attr=  aeol= core.autocrlf=false core.eol=lf file=LF_nul
not ok 506 - ls-files --eol attr=  aeol= core.autocrlf=true core.eol=lf
not ok 507 - checkout attr=  aeol= core.autocrlf=true core.eol=lf file=LF
not ok 508 - checkout attr=  aeol= core.autocrlf=true core.eol=lf file=CRLF
not ok 509 - checkout attr=  aeol= core.autocrlf=true core.eol=lf file=CRLF_mix_LF
not ok 510 - checkout attr=  aeol= core.autocrlf=true core.eol=lf file=LF_mix_CR
not ok 511 - checkout attr=  aeol= core.autocrlf=true core.eol=lf file=LF_nul
not ok 512 - ls-files --eol attr=auto  aeol= core.autocrlf=true core.eol=lf
not ok 513 - checkout attr=auto  aeol= core.autocrlf=true core.eol=lf file=LF
not ok 514 - checkout attr=auto  aeol= core.autocrlf=true core.eol=lf file=CRLF
not ok 515 - checkout attr=auto  aeol= core.autocrlf=true core.eol=lf file=CRLF_mix_LF
not ok 516 - checkout attr=auto  aeol= core.autocrlf=true core.eol=lf file=LF_mix_CR
not ok 517 - checkout attr=auto  aeol= core.autocrlf=true core.eol=lf file=LF_nul
not ok 518 - ls-files --eol attr=text  aeol= core.autocrlf=true core.eol=lf
not ok 519 - checkout attr=text  aeol= core.autocrlf=true core.eol=lf file=LF
not ok 520 - checkout attr=text  aeol= core.autocrlf=true core.eol=lf file=CRLF
not ok 521 - checkout attr=text  aeol= core.autocrlf=true core.eol=lf file=CRLF_mix_LF
not ok 522 - checkout attr=text  aeol= core.autocrlf=true core.eol=lf file=LF_mix_CR
not ok 523 - checkout attr=text  aeol= core.autocrlf=true core.eol=lf file=LF_nul
not ok 524 - ls-files --eol attr=text  aeol= core.autocrlf=input core.eol=lf
not ok 525 - checkout attr=text  aeol= core.autocrlf=input core.eol=lf file=LF
not ok 526 - checkout attr=text  aeol= core.autocrlf=input core.eol=lf file=CRLF
not ok 527 - checkout attr=text  aeol= core.autocrlf=input core.eol=lf file=CRLF_mix_LF
not ok 528 - checkout attr=text  aeol= core.autocrlf=input core.eol=lf file=LF_mix_CR
not ok 529 - checkout attr=text  aeol= core.autocrlf=input core.eol=lf file=LF_nul
not ok 530 - ls-files --eol attr=auto  aeol= core.autocrlf=input core.eol=lf
not ok 531 - checkout attr=auto  aeol= core.autocrlf=input core.eol=lf file=LF
not ok 532 - checkout attr=auto  aeol= core.autocrlf=input core.eol=lf file=CRLF
not ok 533 - checkout attr=auto  aeol= core.autocrlf=input core.eol=lf file=CRLF_mix_LF
not ok 534 - checkout attr=auto  aeol= core.autocrlf=input core.eol=lf file=LF_mix_CR
not ok 535 - checkout attr=auto  aeol= core.autocrlf=input core.eol=lf file=LF_nul
not ok 536 - ls-files --eol attr=-text  aeol= core.autocrlf=true core.eol=crlf
not ok 537 - checkout attr=-text  aeol= core.autocrlf=true core.eol=crlf file=LF
not ok 538 - checkout attr=-text  aeol= core.autocrlf=true core.eol=crlf file=CRLF
not ok 539 - checkout attr=-text  aeol= core.autocrlf=true core.eol=crlf file=CRLF_mix_LF
not ok 540 - checkout attr=-text  aeol= core.autocrlf=true core.eol=crlf file=LF_mix_CR
not ok 541 - checkout attr=-text  aeol= core.autocrlf=true core.eol=crlf file=LF_nul
not ok 542 - ls-files --eol attr=-text  aeol=lf core.autocrlf=true core.eol=crlf
not ok 543 - checkout attr=-text  aeol=lf core.autocrlf=true core.eol=crlf file=LF
not ok 544 - checkout attr=-text  aeol=lf core.autocrlf=true core.eol=crlf file=CRLF
not ok 545 - checkout attr=-text  aeol=lf core.autocrlf=true core.eol=crlf file=CRLF_mix_LF
not ok 546 - checkout attr=-text  aeol=lf core.autocrlf=true core.eol=crlf file=LF_mix_CR
not ok 547 - checkout attr=-text  aeol=lf core.autocrlf=true core.eol=crlf file=LF_nul
not ok 548 - ls-files --eol attr=-text  aeol=crlf core.autocrlf=true core.eol=crlf
not ok 549 - checkout attr=-text  aeol=crlf core.autocrlf=true core.eol=crlf file=LF
not ok 550 - checkout attr=-text  aeol=crlf core.autocrlf=true core.eol=crlf file=CRLF
not ok 551 - checkout attr=-text  aeol=crlf core.autocrlf=true core.eol=crlf file=CRLF_mix_LF
not ok 552 - checkout attr=-text  aeol=crlf core.autocrlf=true core.eol=crlf file=LF_mix_CR
not ok 553 - checkout attr=-text  aeol=crlf core.autocrlf=true core.eol=crlf file=LF_nul
not ok 554 - ls-files --eol attr=text  aeol=lf core.autocrlf=true core.eol=crlf
not ok 555 - checkout attr=text  aeol=lf core.autocrlf=true core.eol=crlf file=LF
not ok 556 - checkout attr=text  aeol=lf core.autocrlf=true core.eol=crlf file=CRLF
not ok 557 - checkout attr=text  aeol=lf core.autocrlf=true core.eol=crlf file=CRLF_mix_LF
not ok 558 - checkout attr=text  aeol=lf core.autocrlf=true core.eol=crlf file=LF_mix_CR
not ok 559 - checkout attr=text  aeol=lf core.autocrlf=true core.eol=crlf file=LF_nul
not ok 560 - ls-files --eol attr=text  aeol=crlf core.autocrlf=true core.eol=crlf
not ok 561 - checkout attr=text  aeol=crlf core.autocrlf=true core.eol=crlf file=LF
not ok 562 - checkout attr=text  aeol=crlf core.autocrlf=true core.eol=crlf file=CRLF
not ok 563 - checkout attr=text  aeol=crlf core.autocrlf=true core.eol=crlf file=CRLF_mix_LF
not ok 564 - checkout attr=text  aeol=crlf core.autocrlf=true core.eol=crlf file=LF_mix_CR
not ok 565 - checkout attr=text  aeol=crlf core.autocrlf=true core.eol=crlf file=LF_nul
not ok 566 - ls-files --eol attr=auto  aeol=lf core.autocrlf=true core.eol=crlf
not ok 567 - checkout attr=auto  aeol=lf core.autocrlf=true core.eol=crlf file=LF
not ok 568 - checkout attr=auto  aeol=lf core.autocrlf=true core.eol=crlf file=CRLF
not ok 569 - checkout attr=auto  aeol=lf core.autocrlf=true core.eol=crlf file=CRLF_mix_LF
not ok 570 - checkout attr=auto  aeol=lf core.autocrlf=true core.eol=crlf file=LF_mix_CR
not ok 571 - checkout attr=auto  aeol=lf core.autocrlf=true core.eol=crlf file=LF_nul
not ok 572 - ls-files --eol attr=auto  aeol=crlf core.autocrlf=true core.eol=crlf
not ok 573 - checkout attr=auto  aeol=crlf core.autocrlf=true core.eol=crlf file=LF
not ok 574 - checkout attr=auto  aeol=crlf core.autocrlf=true core.eol=crlf file=CRLF
not ok 575 - checkout attr=auto  aeol=crlf core.autocrlf=true core.eol=crlf file=CRLF_mix_LF
not ok 576 - checkout attr=auto  aeol=crlf core.autocrlf=true core.eol=crlf file=LF_mix_CR
not ok 577 - checkout attr=auto  aeol=crlf core.autocrlf=true core.eol=crlf file=LF_nul
not ok 578 - ls-files --eol attr=-text  aeol= core.autocrlf=false core.eol=crlf
not ok 579 - checkout attr=-text  aeol= core.autocrlf=false core.eol=crlf file=LF
not ok 580 - checkout attr=-text  aeol= core.autocrlf=false core.eol=crlf file=CRLF
not ok 581 - checkout attr=-text  aeol= core.autocrlf=false core.eol=crlf file=CRLF_mix_LF
not ok 582 - checkout attr=-text  aeol= core.autocrlf=false core.eol=crlf file=LF_mix_CR
not ok 583 - checkout attr=-text  aeol= core.autocrlf=false core.eol=crlf file=LF_nul
not ok 584 - ls-files --eol attr=-text  aeol=lf core.autocrlf=false core.eol=crlf
not ok 585 - checkout attr=-text  aeol=lf core.autocrlf=false core.eol=crlf file=LF
not ok 586 - checkout attr=-text  aeol=lf core.autocrlf=false core.eol=crlf file=CRLF
not ok 587 - checkout attr=-text  aeol=lf core.autocrlf=false core.eol=crlf file=CRLF_mix_LF
not ok 588 - checkout attr=-text  aeol=lf core.autocrlf=false core.eol=crlf file=LF_mix_CR
not ok 589 - checkout attr=-text  aeol=lf core.autocrlf=false core.eol=crlf file=LF_nul
not ok 590 - ls-files --eol attr=-text  aeol=crlf core.autocrlf=false core.eol=crlf
not ok 591 - checkout attr=-text  aeol=crlf core.autocrlf=false core.eol=crlf file=LF
not ok 592 - checkout attr=-text  aeol=crlf core.autocrlf=false core.eol=crlf file=CRLF
not ok 593 - checkout attr=-text  aeol=crlf core.autocrlf=false core.eol=crlf file=CRLF_mix_LF
not ok 594 - checkout attr=-text  aeol=crlf core.autocrlf=false core.eol=crlf file=LF_mix_CR
not ok 595 - checkout attr=-text  aeol=crlf core.autocrlf=false core.eol=crlf file=LF_nul
not ok 596 - ls-files --eol attr=text  aeol=lf core.autocrlf=false core.eol=crlf
not ok 597 - checkout attr=text  aeol=lf core.autocrlf=false core.eol=crlf file=LF
not ok 598 - checkout attr=text  aeol=lf core.autocrlf=false core.eol=crlf file=CRLF
not ok 599 - checkout attr=text  aeol=lf core.autocrlf=false core.eol=crlf file=CRLF_mix_LF
not ok 600 - checkout attr=text  aeol=lf core.autocrlf=false core.eol=crlf file=LF_mix_CR
not ok 601 - checkout attr=text  aeol=lf core.autocrlf=false core.eol=crlf file=LF_nul
not ok 602 - ls-files --eol attr=text  aeol=crlf core.autocrlf=false core.eol=crlf
not ok 603 - checkout attr=text  aeol=crlf core.autocrlf=false core.eol=crlf file=LF
not ok 604 - checkout attr=text  aeol=crlf core.autocrlf=false core.eol=crlf file=CRLF
not ok 605 - checkout attr=text  aeol=crlf core.autocrlf=false core.eol=crlf file=CRLF_mix_LF
not ok 606 - checkout attr=text  aeol=crlf core.autocrlf=false core.eol=crlf file=LF_mix_CR
not ok 607 - checkout attr=text  aeol=crlf core.autocrlf=false core.eol=crlf file=LF_nul
not ok 608 - ls-files --eol attr=auto  aeol=lf core.autocrlf=false core.eol=crlf
not ok 609 - checkout attr=auto  aeol=lf core.autocrlf=false core.eol=crlf file=LF
not ok 610 - checkout attr=auto  aeol=lf core.autocrlf=false core.eol=crlf file=CRLF
not ok 611 - checkout attr=auto  aeol=lf core.autocrlf=false core.eol=crlf file=CRLF_mix_LF
not ok 612 - checkout attr=auto  aeol=lf core.autocrlf=false core.eol=crlf file=LF_mix_CR
not ok 613 - checkout attr=auto  aeol=lf core.autocrlf=false core.eol=crlf file=LF_nul
not ok 614 - ls-files --eol attr=auto  aeol=crlf core.autocrlf=false core.eol=crlf
not ok 615 - checkout attr=auto  aeol=crlf core.autocrlf=false core.eol=crlf file=LF
not ok 616 - checkout attr=auto  aeol=crlf core.autocrlf=false core.eol=crlf file=CRLF
not ok 617 - checkout attr=auto  aeol=crlf core.autocrlf=false core.eol=crlf file=CRLF_mix_LF
not ok 618 - checkout attr=auto  aeol=crlf core.autocrlf=false core.eol=crlf file=LF_mix_CR
not ok 619 - checkout attr=auto  aeol=crlf core.autocrlf=false core.eol=crlf file=LF_nul
not ok 620 - ls-files --eol attr=-text  aeol= core.autocrlf=input core.eol=crlf
not ok 621 - checkout attr=-text  aeol= core.autocrlf=input core.eol=crlf file=LF
not ok 622 - checkout attr=-text  aeol= core.autocrlf=input core.eol=crlf file=CRLF
not ok 623 - checkout attr=-text  aeol= core.autocrlf=input core.eol=crlf file=CRLF_mix_LF
not ok 624 - checkout attr=-text  aeol= core.autocrlf=input core.eol=crlf file=LF_mix_CR
not ok 625 - checkout attr=-text  aeol= core.autocrlf=input core.eol=crlf file=LF_nul
not ok 626 - ls-files --eol attr=-text  aeol=lf core.autocrlf=input core.eol=crlf
not ok 627 - checkout attr=-text  aeol=lf core.autocrlf=input core.eol=crlf file=LF
not ok 628 - checkout attr=-text  aeol=lf core.autocrlf=input core.eol=crlf file=CRLF
not ok 629 - checkout attr=-text  aeol=lf core.autocrlf=input core.eol=crlf file=CRLF_mix_LF
not ok 630 - checkout attr=-text  aeol=lf core.autocrlf=input core.eol=crlf file=LF_mix_CR
not ok 631 - checkout attr=-text  aeol=lf core.autocrlf=input core.eol=crlf file=LF_nul
not ok 632 - ls-files --eol attr=-text  aeol=crlf core.autocrlf=input core.eol=crlf
not ok 633 - checkout attr=-text  aeol=crlf core.autocrlf=input core.eol=crlf file=LF
not ok 634 - checkout attr=-text  aeol=crlf core.autocrlf=input core.eol=crlf file=CRLF
not ok 635 - checkout attr=-text  aeol=crlf core.autocrlf=input core.eol=crlf file=CRLF_mix_LF
not ok 636 - checkout attr=-text  aeol=crlf core.autocrlf=input core.eol=crlf file=LF_mix_CR
not ok 637 - checkout attr=-text  aeol=crlf core.autocrlf=input core.eol=crlf file=LF_nul
not ok 638 - ls-files --eol attr=text  aeol=lf core.autocrlf=input core.eol=crlf
not ok 639 - checkout attr=text  aeol=lf core.autocrlf=input core.eol=crlf file=LF
not ok 640 - checkout attr=text  aeol=lf core.autocrlf=input core.eol=crlf file=CRLF
not ok 641 - checkout attr=text  aeol=lf core.autocrlf=input core.eol=crlf file=CRLF_mix_LF
not ok 642 - checkout attr=text  aeol=lf core.autocrlf=input core.eol=crlf file=LF_mix_CR
not ok 643 - checkout attr=text  aeol=lf core.autocrlf=input core.eol=crlf file=LF_nul
not ok 644 - ls-files --eol attr=text  aeol=crlf core.autocrlf=input core.eol=crlf
not ok 645 - checkout attr=text  aeol=crlf core.autocrlf=input core.eol=crlf file=LF
not ok 646 - checkout attr=text  aeol=crlf core.autocrlf=input core.eol=crlf file=CRLF
not ok 647 - checkout attr=text  aeol=crlf core.autocrlf=input core.eol=crlf file=CRLF_mix_LF
not ok 648 - checkout attr=text  aeol=crlf core.autocrlf=input core.eol=crlf file=LF_mix_CR
not ok 649 - checkout attr=text  aeol=crlf core.autocrlf=input core.eol=crlf file=LF_nul
not ok 650 - ls-files --eol attr=auto  aeol=lf core.autocrlf=input core.eol=crlf
not ok 651 - checkout attr=auto  aeol=lf core.autocrlf=input core.eol=crlf file=LF
not ok 652 - checkout attr=auto  aeol=lf core.autocrlf=input core.eol=crlf file=CRLF
not ok 653 - checkout attr=auto  aeol=lf core.autocrlf=input core.eol=crlf file=CRLF_mix_LF
not ok 654 - checkout attr=auto  aeol=lf core.autocrlf=input core.eol=crlf file=LF_mix_CR
not ok 655 - checkout attr=auto  aeol=lf core.autocrlf=input core.eol=crlf file=LF_nul
not ok 656 - ls-files --eol attr=auto  aeol=crlf core.autocrlf=input core.eol=crlf
not ok 657 - checkout attr=auto  aeol=crlf core.autocrlf=input core.eol=crlf file=LF
not ok 658 - checkout attr=auto  aeol=crlf core.autocrlf=input core.eol=crlf file=CRLF
not ok 659 - checkout attr=auto  aeol=crlf core.autocrlf=input core.eol=crlf file=CRLF_mix_LF
not ok 660 - checkout attr=auto  aeol=crlf core.autocrlf=input core.eol=crlf file=LF_mix_CR
not ok 661 - checkout attr=auto  aeol=crlf core.autocrlf=input core.eol=crlf file=LF_nul
not ok 662 - ls-files --eol attr=  aeol= core.autocrlf=false core.eol=crlf
not ok 663 - checkout attr=  aeol= core.autocrlf=false core.eol=crlf file=LF
not ok 664 - checkout attr=  aeol= core.autocrlf=false core.eol=crlf file=CRLF
not ok 665 - checkout attr=  aeol= core.autocrlf=false core.eol=crlf file=CRLF_mix_LF
not ok 666 - checkout attr=  aeol= core.autocrlf=false core.eol=crlf file=LF_mix_CR
not ok 667 - checkout attr=  aeol= core.autocrlf=false core.eol=crlf file=LF_nul
not ok 668 - ls-files --eol attr=  aeol= core.autocrlf=true core.eol=crlf
not ok 669 - checkout attr=  aeol= core.autocrlf=true core.eol=crlf file=LF
not ok 670 - checkout attr=  aeol= core.autocrlf=true core.eol=crlf file=CRLF
not ok 671 - checkout attr=  aeol= core.autocrlf=true core.eol=crlf file=CRLF_mix_LF
not ok 672 - checkout attr=  aeol= core.autocrlf=true core.eol=crlf file=LF_mix_CR
not ok 673 - checkout attr=  aeol= core.autocrlf=true core.eol=crlf file=LF_nul
not ok 674 - ls-files --eol attr=auto  aeol= core.autocrlf=true core.eol=crlf
not ok 675 - checkout attr=auto  aeol= core.autocrlf=true core.eol=crlf file=LF
not ok 676 - checkout attr=auto  aeol= core.autocrlf=true core.eol=crlf file=CRLF
not ok 677 - checkout attr=auto  aeol= core.autocrlf=true core.eol=crlf file=CRLF_mix_LF
not ok 678 - checkout attr=auto  aeol= core.autocrlf=true core.eol=crlf file=LF_mix_CR
not ok 679 - checkout attr=auto  aeol= core.autocrlf=true core.eol=crlf file=LF_nul
not ok 680 - ls-files --eol attr=text  aeol= core.autocrlf=true core.eol=crlf
not ok 681 - checkout attr=text  aeol= core.autocrlf=true core.eol=crlf file=LF
not ok 682 - checkout attr=text  aeol= core.autocrlf=true core.eol=crlf file=CRLF
not ok 683 - checkout attr=text  aeol= core.autocrlf=true core.eol=crlf file=CRLF_mix_LF
not ok 684 - checkout attr=text  aeol= core.autocrlf=true core.eol=crlf file=LF_mix_CR
not ok 685 - checkout attr=text  aeol= core.autocrlf=true core.eol=crlf file=LF_nul
not ok 686 - ls-files --eol attr=text  aeol= core.autocrlf=input core.eol=crlf
not ok 687 - checkout attr=text  aeol= core.autocrlf=input core.eol=crlf file=LF
not ok 688 - checkout attr=text  aeol= core.autocrlf=input core.eol=crlf file=CRLF
not ok 689 - checkout attr=text  aeol= core.autocrlf=input core.eol=crlf file=CRLF_mix_LF
not ok 690 - checkout attr=text  aeol= core.autocrlf=input core.eol=crlf file=LF_mix_CR
not ok 691 - checkout attr=text  aeol= core.autocrlf=input core.eol=crlf file=LF_nul
not ok 692 - ls-files --eol attr=auto  aeol= core.autocrlf=input core.eol=crlf
not ok 693 - checkout attr=auto  aeol= core.autocrlf=input core.eol=crlf file=LF
not ok 694 - checkout attr=auto  aeol= core.autocrlf=input core.eol=crlf file=CRLF
not ok 695 - checkout attr=auto  aeol= core.autocrlf=input core.eol=crlf file=CRLF_mix_LF
not ok 696 - checkout attr=auto  aeol= core.autocrlf=input core.eol=crlf file=LF_mix_CR
not ok 697 - checkout attr=auto  aeol= core.autocrlf=input core.eol=crlf file=LF_nul
not ok 698 - ls-files --eol attr=-text  aeol= core.autocrlf=true core.eol=native
not ok 699 - checkout attr=-text  aeol= core.autocrlf=true core.eol=native file=LF
not ok 700 - checkout attr=-text  aeol= core.autocrlf=true core.eol=native file=CRLF
not ok 701 - checkout attr=-text  aeol= core.autocrlf=true core.eol=native file=CRLF_mix_LF
not ok 702 - checkout attr=-text  aeol= core.autocrlf=true core.eol=native file=LF_mix_CR
not ok 703 - checkout attr=-text  aeol= core.autocrlf=true core.eol=native file=LF_nul
not ok 704 - ls-files --eol attr=-text  aeol=lf core.autocrlf=true core.eol=native
not ok 705 - checkout attr=-text  aeol=lf core.autocrlf=true core.eol=native file=LF
not ok 706 - checkout attr=-text  aeol=lf core.autocrlf=true core.eol=native file=CRLF
not ok 707 - checkout attr=-text  aeol=lf core.autocrlf=true core.eol=native file=CRLF_mix_LF
not ok 708 - checkout attr=-text  aeol=lf core.autocrlf=true core.eol=native file=LF_mix_CR
not ok 709 - checkout attr=-text  aeol=lf core.autocrlf=true core.eol=native file=LF_nul
not ok 710 - ls-files --eol attr=-text  aeol=crlf core.autocrlf=true core.eol=native
not ok 711 - checkout attr=-text  aeol=crlf core.autocrlf=true core.eol=native file=LF
not ok 712 - checkout attr=-text  aeol=crlf core.autocrlf=true core.eol=native file=CRLF
not ok 713 - checkout attr=-text  aeol=crlf core.autocrlf=true core.eol=native file=CRLF_mix_LF
not ok 714 - checkout attr=-text  aeol=crlf core.autocrlf=true core.eol=native file=LF_mix_CR
not ok 715 - checkout attr=-text  aeol=crlf core.autocrlf=true core.eol=native file=LF_nul
not ok 716 - ls-files --eol attr=text  aeol=lf core.autocrlf=true core.eol=native
not ok 717 - checkout attr=text  aeol=lf core.autocrlf=true core.eol=native file=LF
not ok 718 - checkout attr=text  aeol=lf core.autocrlf=true core.eol=native file=CRLF
not ok 719 - checkout attr=text  aeol=lf core.autocrlf=true core.eol=native file=CRLF_mix_LF
not ok 720 - checkout attr=text  aeol=lf core.autocrlf=true core.eol=native file=LF_mix_CR
not ok 721 - checkout attr=text  aeol=lf core.autocrlf=true core.eol=native file=LF_nul
not ok 722 - ls-files --eol attr=text  aeol=crlf core.autocrlf=true core.eol=native
not ok 723 - checkout attr=text  aeol=crlf core.autocrlf=true core.eol=native file=LF
not ok 724 - checkout attr=text  aeol=crlf core.autocrlf=true core.eol=native file=CRLF
not ok 725 - checkout attr=text  aeol=crlf core.autocrlf=true core.eol=native file=CRLF_mix_LF
not ok 726 - checkout attr=text  aeol=crlf core.autocrlf=true core.eol=native file=LF_mix_CR
not ok 727 - checkout attr=text  aeol=crlf core.autocrlf=true core.eol=native file=LF_nul
not ok 728 - ls-files --eol attr=auto  aeol=lf core.autocrlf=true core.eol=native
not ok 729 - checkout attr=auto  aeol=lf core.autocrlf=true core.eol=native file=LF
not ok 730 - checkout attr=auto  aeol=lf core.autocrlf=true core.eol=native file=CRLF
not ok 731 - checkout attr=auto  aeol=lf core.autocrlf=true core.eol=native file=CRLF_mix_LF
not ok 732 - checkout attr=auto  aeol=lf core.autocrlf=true core.eol=native file=LF_mix_CR
not ok 733 - checkout attr=auto  aeol=lf core.autocrlf=true core.eol=native file=LF_nul
not ok 734 - ls-files --eol attr=auto  aeol=crlf core.autocrlf=true core.eol=native
not ok 735 - checkout attr=auto  aeol=crlf core.autocrlf=true core.eol=native file=LF
not ok 736 - checkout attr=auto  aeol=crlf core.autocrlf=true core.eol=native file=CRLF
not ok 737 - checkout attr=auto  aeol=crlf core.autocrlf=true core.eol=native file=CRLF_mix_LF
not ok 738 - checkout attr=auto  aeol=crlf core.autocrlf=true core.eol=native file=LF_mix_CR
not ok 739 - checkout attr=auto  aeol=crlf core.autocrlf=true core.eol=native file=LF_nul
not ok 740 - ls-files --eol attr=-text  aeol= core.autocrlf=false core.eol=native
not ok 741 - checkout attr=-text  aeol= core.autocrlf=false core.eol=native file=LF
not ok 742 - checkout attr=-text  aeol= core.autocrlf=false core.eol=native file=CRLF
not ok 743 - checkout attr=-text  aeol= core.autocrlf=false core.eol=native file=CRLF_mix_LF
not ok 744 - checkout attr=-text  aeol= core.autocrlf=false core.eol=native file=LF_mix_CR
not ok 745 - checkout attr=-text  aeol= core.autocrlf=false core.eol=native file=LF_nul
not ok 746 - ls-files --eol attr=-text  aeol=lf core.autocrlf=false core.eol=native
not ok 747 - checkout attr=-text  aeol=lf core.autocrlf=false core.eol=native file=LF
not ok 748 - checkout attr=-text  aeol=lf core.autocrlf=false core.eol=native file=CRLF
not ok 749 - checkout attr=-text  aeol=lf core.autocrlf=false core.eol=native file=CRLF_mix_LF
not ok 750 - checkout attr=-text  aeol=lf core.autocrlf=false core.eol=native file=LF_mix_CR
not ok 751 - checkout attr=-text  aeol=lf core.autocrlf=false core.eol=native file=LF_nul
not ok 752 - ls-files --eol attr=-text  aeol=crlf core.autocrlf=false core.eol=native
not ok 753 - checkout attr=-text  aeol=crlf core.autocrlf=false core.eol=native file=LF
not ok 754 - checkout attr=-text  aeol=crlf core.autocrlf=false core.eol=native file=CRLF
not ok 755 - checkout attr=-text  aeol=crlf core.autocrlf=false core.eol=native file=CRLF_mix_LF
not ok 756 - checkout attr=-text  aeol=crlf core.autocrlf=false core.eol=native file=LF_mix_CR
not ok 757 - checkout attr=-text  aeol=crlf core.autocrlf=false core.eol=native file=LF_nul
not ok 758 - ls-files --eol attr=text  aeol=lf core.autocrlf=false core.eol=native
not ok 759 - checkout attr=text  aeol=lf core.autocrlf=false core.eol=native file=LF
not ok 760 - checkout attr=text  aeol=lf core.autocrlf=false core.eol=native file=CRLF
not ok 761 - checkout attr=text  aeol=lf core.autocrlf=false core.eol=native file=CRLF_mix_LF
not ok 762 - checkout attr=text  aeol=lf core.autocrlf=false core.eol=native file=LF_mix_CR
not ok 763 - checkout attr=text  aeol=lf core.autocrlf=false core.eol=native file=LF_nul
not ok 764 - ls-files --eol attr=text  aeol=crlf core.autocrlf=false core.eol=native
not ok 765 - checkout attr=text  aeol=crlf core.autocrlf=false core.eol=native file=LF
not ok 766 - checkout attr=text  aeol=crlf core.autocrlf=false core.eol=native file=CRLF
not ok 767 - checkout attr=text  aeol=crlf core.autocrlf=false core.eol=native file=CRLF_mix_LF
not ok 768 - checkout attr=text  aeol=crlf core.autocrlf=false core.eol=native file=LF_mix_CR
not ok 769 - checkout attr=text  aeol=crlf core.autocrlf=false core.eol=native file=LF_nul
not ok 770 - ls-files --eol attr=auto  aeol=lf core.autocrlf=false core.eol=native
not ok 771 - checkout attr=auto  aeol=lf core.autocrlf=false core.eol=native file=LF
not ok 772 - checkout attr=auto  aeol=lf core.autocrlf=false core.eol=native file=CRLF
not ok 773 - checkout attr=auto  aeol=lf core.autocrlf=false core.eol=native file=CRLF_mix_LF
not ok 774 - checkout attr=auto  aeol=lf core.autocrlf=false core.eol=native file=LF_mix_CR
not ok 775 - checkout attr=auto  aeol=lf core.autocrlf=false core.eol=native file=LF_nul
not ok 776 - ls-files --eol attr=auto  aeol=crlf core.autocrlf=false core.eol=native
not ok 777 - checkout attr=auto  aeol=crlf core.autocrlf=false core.eol=native file=LF
not ok 778 - checkout attr=auto  aeol=crlf core.autocrlf=false core.eol=native file=CRLF
not ok 779 - checkout attr=auto  aeol=crlf core.autocrlf=false core.eol=native file=CRLF_mix_LF
not ok 780 - checkout attr=auto  aeol=crlf core.autocrlf=false core.eol=native file=LF_mix_CR
not ok 781 - checkout attr=auto  aeol=crlf core.autocrlf=false core.eol=native file=LF_nul
not ok 782 - ls-files --eol attr=-text  aeol= core.autocrlf=input core.eol=native
not ok 783 - checkout attr=-text  aeol= core.autocrlf=input core.eol=native file=LF
not ok 784 - checkout attr=-text  aeol= core.autocrlf=input core.eol=native file=CRLF
not ok 785 - checkout attr=-text  aeol= core.autocrlf=input core.eol=native file=CRLF_mix_LF
not ok 786 - checkout attr=-text  aeol= core.autocrlf=input core.eol=native file=LF_mix_CR
not ok 787 - checkout attr=-text  aeol= core.autocrlf=input core.eol=native file=LF_nul
not ok 788 - ls-files --eol attr=-text  aeol=lf core.autocrlf=input core.eol=native
not ok 789 - checkout attr=-text  aeol=lf core.autocrlf=input core.eol=native file=LF
not ok 790 - checkout attr=-text  aeol=lf core.autocrlf=input core.eol=native file=CRLF
not ok 791 - checkout attr=-text  aeol=lf core.autocrlf=input core.eol=native file=CRLF_mix_LF
not ok 792 - checkout attr=-text  aeol=lf core.autocrlf=input core.eol=native file=LF_mix_CR
not ok 793 - checkout attr=-text  aeol=lf core.autocrlf=input core.eol=native file=LF_nul
not ok 794 - ls-files --eol attr=-text  aeol=crlf core.autocrlf=input core.eol=native
not ok 795 - checkout attr=-text  aeol=crlf core.autocrlf=input core.eol=native file=LF
not ok 796 - checkout attr=-text  aeol=crlf core.autocrlf=input core.eol=native file=CRLF
not ok 797 - checkout attr=-text  aeol=crlf core.autocrlf=input core.eol=native file=CRLF_mix_LF
not ok 798 - checkout attr=-text  aeol=crlf core.autocrlf=input core.eol=native file=LF_mix_CR
not ok 799 - checkout attr=-text  aeol=crlf core.autocrlf=input core.eol=native file=LF_nul
not ok 800 - ls-files --eol attr=text  aeol=lf core.autocrlf=input core.eol=native
not ok 801 - checkout attr=text  aeol=lf core.autocrlf=input core.eol=native file=LF
not ok 802 - checkout attr=text  aeol=lf core.autocrlf=input core.eol=native file=CRLF
not ok 803 - checkout attr=text  aeol=lf core.autocrlf=input core.eol=native file=CRLF_mix_LF
not ok 804 - checkout attr=text  aeol=lf core.autocrlf=input core.eol=native file=LF_mix_CR
not ok 805 - checkout attr=text  aeol=lf core.autocrlf=input core.eol=native file=LF_nul
not ok 806 - ls-files --eol attr=text  aeol=crlf core.autocrlf=input core.eol=native
not ok 807 - checkout attr=text  aeol=crlf core.autocrlf=input core.eol=native file=LF
not ok 808 - checkout attr=text  aeol=crlf core.autocrlf=input core.eol=native file=CRLF
not ok 809 - checkout attr=text  aeol=crlf core.autocrlf=input core.eol=native file=CRLF_mix_LF
not ok 810 - checkout attr=text  aeol=crlf core.autocrlf=input core.eol=native file=LF_mix_CR
not ok 811 - checkout attr=text  aeol=crlf core.autocrlf=input core.eol=native file=LF_nul
not ok 812 - ls-files --eol attr=auto  aeol=lf core.autocrlf=input core.eol=native
not ok 813 - checkout attr=auto  aeol=lf core.autocrlf=input core.eol=native file=LF
not ok 814 - checkout attr=auto  aeol=lf core.autocrlf=input core.eol=native file=CRLF
not ok 815 - checkout attr=auto  aeol=lf core.autocrlf=input core.eol=native file=CRLF_mix_LF
not ok 816 - checkout attr=auto  aeol=lf core.autocrlf=input core.eol=native file=LF_mix_CR
not ok 817 - checkout attr=auto  aeol=lf core.autocrlf=input core.eol=native file=LF_nul
not ok 818 - ls-files --eol attr=auto  aeol=crlf core.autocrlf=input core.eol=native
not ok 819 - checkout attr=auto  aeol=crlf core.autocrlf=input core.eol=native file=LF
not ok 820 - checkout attr=auto  aeol=crlf core.autocrlf=input core.eol=native file=CRLF
not ok 821 - checkout attr=auto  aeol=crlf core.autocrlf=input core.eol=native file=CRLF_mix_LF
not ok 822 - checkout attr=auto  aeol=crlf core.autocrlf=input core.eol=native file=LF_mix_CR
not ok 823 - checkout attr=auto  aeol=crlf core.autocrlf=input core.eol=native file=LF_nul
not ok 824 - ls-files --eol attr=  aeol= core.autocrlf=false core.eol=native
not ok 825 - checkout attr=  aeol= core.autocrlf=false core.eol=native file=LF
not ok 826 - checkout attr=  aeol= core.autocrlf=false core.eol=native file=CRLF
not ok 827 - checkout attr=  aeol= core.autocrlf=false core.eol=native file=CRLF_mix_LF
not ok 828 - checkout attr=  aeol= core.autocrlf=false core.eol=native file=LF_mix_CR
not ok 829 - checkout attr=  aeol= core.autocrlf=false core.eol=native file=LF_nul
not ok 830 - ls-files --eol attr=  aeol= core.autocrlf=true core.eol=native
not ok 831 - checkout attr=  aeol= core.autocrlf=true core.eol=native file=LF
not ok 832 - checkout attr=  aeol= core.autocrlf=true core.eol=native file=CRLF
not ok 833 - checkout attr=  aeol= core.autocrlf=true core.eol=native file=CRLF_mix_LF
not ok 834 - checkout attr=  aeol= core.autocrlf=true core.eol=native file=LF_mix_CR
not ok 835 - checkout attr=  aeol= core.autocrlf=true core.eol=native file=LF_nul
not ok 836 - ls-files --eol attr=auto  aeol= core.autocrlf=true core.eol=native
not ok 837 - checkout attr=auto  aeol= core.autocrlf=true core.eol=native file=LF
not ok 838 - checkout attr=auto  aeol= core.autocrlf=true core.eol=native file=CRLF
not ok 839 - checkout attr=auto  aeol= core.autocrlf=true core.eol=native file=CRLF_mix_LF
not ok 840 - checkout attr=auto  aeol= core.autocrlf=true core.eol=native file=LF_mix_CR
not ok 841 - checkout attr=auto  aeol= core.autocrlf=true core.eol=native file=LF_nul
not ok 842 - ls-files --eol attr=text  aeol= core.autocrlf=true core.eol=native
not ok 843 - checkout attr=text  aeol= core.autocrlf=true core.eol=native file=LF
not ok 844 - checkout attr=text  aeol= core.autocrlf=true core.eol=native file=CRLF
not ok 845 - checkout attr=text  aeol= core.autocrlf=true core.eol=native file=CRLF_mix_LF
not ok 846 - checkout attr=text  aeol= core.autocrlf=true core.eol=native file=LF_mix_CR
not ok 847 - checkout attr=text  aeol= core.autocrlf=true core.eol=native file=LF_nul
not ok 848 - ls-files --eol attr=text  aeol= core.autocrlf=input core.eol=native
not ok 849 - checkout attr=text  aeol= core.autocrlf=input core.eol=native file=LF
not ok 850 - checkout attr=text  aeol= core.autocrlf=input core.eol=native file=CRLF
not ok 851 - checkout attr=text  aeol= core.autocrlf=input core.eol=native file=CRLF_mix_LF
not ok 852 - checkout attr=text  aeol= core.autocrlf=input core.eol=native file=LF_mix_CR
not ok 853 - checkout attr=text  aeol= core.autocrlf=input core.eol=native file=LF_nul
not ok 854 - ls-files --eol attr=auto  aeol= core.autocrlf=input core.eol=native
not ok 855 - checkout attr=auto  aeol= core.autocrlf=input core.eol=native file=LF
not ok 856 - checkout attr=auto  aeol= core.autocrlf=input core.eol=native file=CRLF
not ok 857 - checkout attr=auto  aeol= core.autocrlf=input core.eol=native file=CRLF_mix_LF
not ok 858 - checkout attr=auto  aeol= core.autocrlf=input core.eol=native file=LF_mix_CR
not ok 859 - checkout attr=auto  aeol= core.autocrlf=input core.eol=native file=LF_nul
not ok 860 - ls-files --eol attr=text  aeol= core.autocrlf=false core.eol=crlf
not ok 861 - checkout attr=text  aeol= core.autocrlf=false core.eol=crlf file=LF
not ok 862 - checkout attr=text  aeol= core.autocrlf=false core.eol=crlf file=CRLF
not ok 863 - checkout attr=text  aeol= core.autocrlf=false core.eol=crlf file=CRLF_mix_LF
not ok 864 - checkout attr=text  aeol= core.autocrlf=false core.eol=crlf file=LF_mix_CR
not ok 865 - checkout attr=text  aeol= core.autocrlf=false core.eol=crlf file=LF_nul
not ok 866 - ls-files --eol attr=text  aeol= core.autocrlf=false core.eol=lf
not ok 867 - checkout attr=text  aeol= core.autocrlf=false core.eol=lf file=LF
not ok 868 - checkout attr=text  aeol= core.autocrlf=false core.eol=lf file=CRLF
not ok 869 - checkout attr=text  aeol= core.autocrlf=false core.eol=lf file=CRLF_mix_LF
not ok 870 - checkout attr=text  aeol= core.autocrlf=false core.eol=lf file=LF_mix_CR
not ok 871 - checkout attr=text  aeol= core.autocrlf=false core.eol=lf file=LF_nul
not ok 872 - ls-files --eol attr=text  aeol= core.autocrlf=false core.eol=
not ok 873 - checkout attr=text  aeol= core.autocrlf=false core.eol= file=LF
not ok 874 - checkout attr=text  aeol= core.autocrlf=false core.eol= file=CRLF
not ok 875 - checkout attr=text  aeol= core.autocrlf=false core.eol= file=CRLF_mix_LF
not ok 876 - checkout attr=text  aeol= core.autocrlf=false core.eol= file=LF_mix_CR
not ok 877 - checkout attr=text  aeol= core.autocrlf=false core.eol= file=LF_nul
not ok 878 - ls-files --eol attr=text  aeol= core.autocrlf=false core.eol=native
not ok 879 - checkout attr=text  aeol= core.autocrlf=false core.eol=native file=LF
not ok 880 - checkout attr=text  aeol= core.autocrlf=false core.eol=native file=CRLF
not ok 881 - checkout attr=text  aeol= core.autocrlf=false core.eol=native file=CRLF_mix_LF
not ok 882 - checkout attr=text  aeol= core.autocrlf=false core.eol=native file=LF_mix_CR
not ok 883 - checkout attr=text  aeol= core.autocrlf=false core.eol=native file=LF_nul
not ok 884 - ls-files --eol attr=auto  aeol= core.autocrlf=false core.eol=
not ok 885 - checkout attr=auto  aeol= core.autocrlf=false core.eol= file=LF
not ok 886 - checkout attr=auto  aeol= core.autocrlf=false core.eol= file=CRLF
not ok 887 - checkout attr=auto  aeol= core.autocrlf=false core.eol= file=CRLF_mix_LF
not ok 888 - checkout attr=auto  aeol= core.autocrlf=false core.eol= file=LF_mix_CR
not ok 889 - checkout attr=auto  aeol= core.autocrlf=false core.eol= file=LF_nul
not ok 890 - ls-files --eol attr=auto  aeol= core.autocrlf=false core.eol=native
not ok 891 - checkout attr=auto  aeol= core.autocrlf=false core.eol=native file=LF
not ok 892 - checkout attr=auto  aeol= core.autocrlf=false core.eol=native file=CRLF
not ok 893 - checkout attr=auto  aeol= core.autocrlf=false core.eol=native file=CRLF_mix_LF
not ok 894 - checkout attr=auto  aeol= core.autocrlf=false core.eol=native file=LF_mix_CR
not ok 895 - checkout attr=auto  aeol= core.autocrlf=false core.eol=native file=LF_nul
not ok 896 - ls-files --eol attr=-text ident aeol= core.autocrlf=true core.eol=lf
not ok 897 - checkout attr=-text ident aeol= core.autocrlf=true core.eol=lf file=LF
not ok 898 - checkout attr=-text ident aeol= core.autocrlf=true core.eol=lf file=CRLF
not ok 899 - checkout attr=-text ident aeol= core.autocrlf=true core.eol=lf file=CRLF_mix_LF
not ok 900 - checkout attr=-text ident aeol= core.autocrlf=true core.eol=lf file=LF_mix_CR
not ok 901 - checkout attr=-text ident aeol= core.autocrlf=true core.eol=lf file=LF_nul
not ok 902 - ls-files --eol attr=-text ident aeol=lf core.autocrlf=true core.eol=lf
not ok 903 - checkout attr=-text ident aeol=lf core.autocrlf=true core.eol=lf file=LF
not ok 904 - checkout attr=-text ident aeol=lf core.autocrlf=true core.eol=lf file=CRLF
not ok 905 - checkout attr=-text ident aeol=lf core.autocrlf=true core.eol=lf file=CRLF_mix_LF
not ok 906 - checkout attr=-text ident aeol=lf core.autocrlf=true core.eol=lf file=LF_mix_CR
not ok 907 - checkout attr=-text ident aeol=lf core.autocrlf=true core.eol=lf file=LF_nul
not ok 908 - ls-files --eol attr=-text ident aeol=crlf core.autocrlf=true core.eol=lf
not ok 909 - checkout attr=-text ident aeol=crlf core.autocrlf=true core.eol=lf file=LF
not ok 910 - checkout attr=-text ident aeol=crlf core.autocrlf=true core.eol=lf file=CRLF
not ok 911 - checkout attr=-text ident aeol=crlf core.autocrlf=true core.eol=lf file=CRLF_mix_LF
not ok 912 - checkout attr=-text ident aeol=crlf core.autocrlf=true core.eol=lf file=LF_mix_CR
not ok 913 - checkout attr=-text ident aeol=crlf core.autocrlf=true core.eol=lf file=LF_nul
not ok 914 - ls-files --eol attr=text ident aeol=lf core.autocrlf=true core.eol=lf
not ok 915 - checkout attr=text ident aeol=lf core.autocrlf=true core.eol=lf file=LF
not ok 916 - checkout attr=text ident aeol=lf core.autocrlf=true core.eol=lf file=CRLF
not ok 917 - checkout attr=text ident aeol=lf core.autocrlf=true core.eol=lf file=CRLF_mix_LF
not ok 918 - checkout attr=text ident aeol=lf core.autocrlf=true core.eol=lf file=LF_mix_CR
not ok 919 - checkout attr=text ident aeol=lf core.autocrlf=true core.eol=lf file=LF_nul
not ok 920 - ls-files --eol attr=text ident aeol=crlf core.autocrlf=true core.eol=lf
not ok 921 - checkout attr=text ident aeol=crlf core.autocrlf=true core.eol=lf file=LF
not ok 922 - checkout attr=text ident aeol=crlf core.autocrlf=true core.eol=lf file=CRLF
not ok 923 - checkout attr=text ident aeol=crlf core.autocrlf=true core.eol=lf file=CRLF_mix_LF
not ok 924 - checkout attr=text ident aeol=crlf core.autocrlf=true core.eol=lf file=LF_mix_CR
not ok 925 - checkout attr=text ident aeol=crlf core.autocrlf=true core.eol=lf file=LF_nul
not ok 926 - ls-files --eol attr=auto ident aeol=lf core.autocrlf=true core.eol=lf
not ok 927 - checkout attr=auto ident aeol=lf core.autocrlf=true core.eol=lf file=LF
not ok 928 - checkout attr=auto ident aeol=lf core.autocrlf=true core.eol=lf file=CRLF
not ok 929 - checkout attr=auto ident aeol=lf core.autocrlf=true core.eol=lf file=CRLF_mix_LF
not ok 930 - checkout attr=auto ident aeol=lf core.autocrlf=true core.eol=lf file=LF_mix_CR
not ok 931 - checkout attr=auto ident aeol=lf core.autocrlf=true core.eol=lf file=LF_nul
not ok 932 - ls-files --eol attr=auto ident aeol=crlf core.autocrlf=true core.eol=lf
not ok 933 - checkout attr=auto ident aeol=crlf core.autocrlf=true core.eol=lf file=LF
not ok 934 - checkout attr=auto ident aeol=crlf core.autocrlf=true core.eol=lf file=CRLF
not ok 935 - checkout attr=auto ident aeol=crlf core.autocrlf=true core.eol=lf file=CRLF_mix_LF
not ok 936 - checkout attr=auto ident aeol=crlf core.autocrlf=true core.eol=lf file=LF_mix_CR
not ok 937 - checkout attr=auto ident aeol=crlf core.autocrlf=true core.eol=lf file=LF_nul
not ok 938 - ls-files --eol attr=-text ident aeol= core.autocrlf=false core.eol=lf
not ok 939 - checkout attr=-text ident aeol= core.autocrlf=false core.eol=lf file=LF
not ok 940 - checkout attr=-text ident aeol= core.autocrlf=false core.eol=lf file=CRLF
not ok 941 - checkout attr=-text ident aeol= core.autocrlf=false core.eol=lf file=CRLF_mix_LF
not ok 942 - checkout attr=-text ident aeol= core.autocrlf=false core.eol=lf file=LF_mix_CR
not ok 943 - checkout attr=-text ident aeol= core.autocrlf=false core.eol=lf file=LF_nul
not ok 944 - ls-files --eol attr=-text ident aeol=lf core.autocrlf=false core.eol=lf
not ok 945 - checkout attr=-text ident aeol=lf core.autocrlf=false core.eol=lf file=LF
not ok 946 - checkout attr=-text ident aeol=lf core.autocrlf=false core.eol=lf file=CRLF
not ok 947 - checkout attr=-text ident aeol=lf core.autocrlf=false core.eol=lf file=CRLF_mix_LF
not ok 948 - checkout attr=-text ident aeol=lf core.autocrlf=false core.eol=lf file=LF_mix_CR
not ok 949 - checkout attr=-text ident aeol=lf core.autocrlf=false core.eol=lf file=LF_nul
not ok 950 - ls-files --eol attr=-text ident aeol=crlf core.autocrlf=false core.eol=lf
not ok 951 - checkout attr=-text ident aeol=crlf core.autocrlf=false core.eol=lf file=LF
not ok 952 - checkout attr=-text ident aeol=crlf core.autocrlf=false core.eol=lf file=CRLF
not ok 953 - checkout attr=-text ident aeol=crlf core.autocrlf=false core.eol=lf file=CRLF_mix_LF
not ok 954 - checkout attr=-text ident aeol=crlf core.autocrlf=false core.eol=lf file=LF_mix_CR
not ok 955 - checkout attr=-text ident aeol=crlf core.autocrlf=false core.eol=lf file=LF_nul
not ok 956 - ls-files --eol attr=text ident aeol=lf core.autocrlf=false core.eol=lf
not ok 957 - checkout attr=text ident aeol=lf core.autocrlf=false core.eol=lf file=LF
not ok 958 - checkout attr=text ident aeol=lf core.autocrlf=false core.eol=lf file=CRLF
not ok 959 - checkout attr=text ident aeol=lf core.autocrlf=false core.eol=lf file=CRLF_mix_LF
not ok 960 - checkout attr=text ident aeol=lf core.autocrlf=false core.eol=lf file=LF_mix_CR
not ok 961 - checkout attr=text ident aeol=lf core.autocrlf=false core.eol=lf file=LF_nul
not ok 962 - ls-files --eol attr=text ident aeol=crlf core.autocrlf=false core.eol=lf
not ok 963 - checkout attr=text ident aeol=crlf core.autocrlf=false core.eol=lf file=LF
not ok 964 - checkout attr=text ident aeol=crlf core.autocrlf=false core.eol=lf file=CRLF
not ok 965 - checkout attr=text ident aeol=crlf core.autocrlf=false core.eol=lf file=CRLF_mix_LF
not ok 966 - checkout attr=text ident aeol=crlf core.autocrlf=false core.eol=lf file=LF_mix_CR
not ok 967 - checkout attr=text ident aeol=crlf core.autocrlf=false core.eol=lf file=LF_nul
not ok 968 - ls-files --eol attr=auto ident aeol=lf core.autocrlf=false core.eol=lf
not ok 969 - checkout attr=auto ident aeol=lf core.autocrlf=false core.eol=lf file=LF
not ok 970 - checkout attr=auto ident aeol=lf core.autocrlf=false core.eol=lf file=CRLF
not ok 971 - checkout attr=auto ident aeol=lf core.autocrlf=false core.eol=lf file=CRLF_mix_LF
not ok 972 - checkout attr=auto ident aeol=lf core.autocrlf=false core.eol=lf file=LF_mix_CR
not ok 973 - checkout attr=auto ident aeol=lf core.autocrlf=false core.eol=lf file=LF_nul
not ok 974 - ls-files --eol attr=auto ident aeol=crlf core.autocrlf=false core.eol=lf
not ok 975 - checkout attr=auto ident aeol=crlf core.autocrlf=false core.eol=lf file=LF
not ok 976 - checkout attr=auto ident aeol=crlf core.autocrlf=false core.eol=lf file=CRLF
not ok 977 - checkout attr=auto ident aeol=crlf core.autocrlf=false core.eol=lf file=CRLF_mix_LF
not ok 978 - checkout attr=auto ident aeol=crlf core.autocrlf=false core.eol=lf file=LF_mix_CR
not ok 979 - checkout attr=auto ident aeol=crlf core.autocrlf=false core.eol=lf file=LF_nul
not ok 980 - ls-files --eol attr=-text ident aeol= core.autocrlf=input core.eol=lf
not ok 981 - checkout attr=-text ident aeol= core.autocrlf=input core.eol=lf file=LF
not ok 982 - checkout attr=-text ident aeol= core.autocrlf=input core.eol=lf file=CRLF
not ok 983 - checkout attr=-text ident aeol= core.autocrlf=input core.eol=lf file=CRLF_mix_LF
not ok 984 - checkout attr=-text ident aeol= core.autocrlf=input core.eol=lf file=LF_mix_CR
not ok 985 - checkout attr=-text ident aeol= core.autocrlf=input core.eol=lf file=LF_nul
not ok 986 - ls-files --eol attr=-text ident aeol=lf core.autocrlf=input core.eol=lf
not ok 987 - checkout attr=-text ident aeol=lf core.autocrlf=input core.eol=lf file=LF
not ok 988 - checkout attr=-text ident aeol=lf core.autocrlf=input core.eol=lf file=CRLF
not ok 989 - checkout attr=-text ident aeol=lf core.autocrlf=input core.eol=lf file=CRLF_mix_LF
not ok 990 - checkout attr=-text ident aeol=lf core.autocrlf=input core.eol=lf file=LF_mix_CR
not ok 991 - checkout attr=-text ident aeol=lf core.autocrlf=input core.eol=lf file=LF_nul
not ok 992 - ls-files --eol attr=-text ident aeol=crlf core.autocrlf=input core.eol=lf
not ok 993 - checkout attr=-text ident aeol=crlf core.autocrlf=input core.eol=lf file=LF
not ok 994 - checkout attr=-text ident aeol=crlf core.autocrlf=input core.eol=lf file=CRLF
not ok 995 - checkout attr=-text ident aeol=crlf core.autocrlf=input core.eol=lf file=CRLF_mix_LF
not ok 996 - checkout attr=-text ident aeol=crlf core.autocrlf=input core.eol=lf file=LF_mix_CR
not ok 997 - checkout attr=-text ident aeol=crlf core.autocrlf=input core.eol=lf file=LF_nul
not ok 998 - ls-files --eol attr=text ident aeol=lf core.autocrlf=input core.eol=lf
not ok 999 - checkout attr=text ident aeol=lf core.autocrlf=input core.eol=lf file=LF
not ok 1000 - checkout attr=text ident aeol=lf core.autocrlf=input core.eol=lf file=CRLF
not ok 1001 - checkout attr=text ident aeol=lf core.autocrlf=input core.eol=lf file=CRLF_mix_LF
not ok 1002 - checkout attr=text ident aeol=lf core.autocrlf=input core.eol=lf file=LF_mix_CR
not ok 1003 - checkout attr=text ident aeol=lf core.autocrlf=input core.eol=lf file=LF_nul
not ok 1004 - ls-files --eol attr=text ident aeol=crlf core.autocrlf=input core.eol=lf
not ok 1005 - checkout attr=text ident aeol=crlf core.autocrlf=input core.eol=lf file=LF
not ok 1006 - checkout attr=text ident aeol=crlf core.autocrlf=input core.eol=lf file=CRLF
not ok 1007 - checkout attr=text ident aeol=crlf core.autocrlf=input core.eol=lf file=CRLF_mix_LF
not ok 1008 - checkout attr=text ident aeol=crlf core.autocrlf=input core.eol=lf file=LF_mix_CR
not ok 1009 - checkout attr=text ident aeol=crlf core.autocrlf=input core.eol=lf file=LF_nul
not ok 1010 - ls-files --eol attr=auto ident aeol=lf core.autocrlf=input core.eol=lf
not ok 1011 - checkout attr=auto ident aeol=lf core.autocrlf=input core.eol=lf file=LF
not ok 1012 - checkout attr=auto ident aeol=lf core.autocrlf=input core.eol=lf file=CRLF
not ok 1013 - checkout attr=auto ident aeol=lf core.autocrlf=input core.eol=lf file=CRLF_mix_LF
not ok 1014 - checkout attr=auto ident aeol=lf core.autocrlf=input core.eol=lf file=LF_mix_CR
not ok 1015 - checkout attr=auto ident aeol=lf core.autocrlf=input core.eol=lf file=LF_nul
not ok 1016 - ls-files --eol attr=auto ident aeol=crlf core.autocrlf=input core.eol=lf
not ok 1017 - checkout attr=auto ident aeol=crlf core.autocrlf=input core.eol=lf file=LF
not ok 1018 - checkout attr=auto ident aeol=crlf core.autocrlf=input core.eol=lf file=CRLF
not ok 1019 - checkout attr=auto ident aeol=crlf core.autocrlf=input core.eol=lf file=CRLF_mix_LF
not ok 1020 - checkout attr=auto ident aeol=crlf core.autocrlf=input core.eol=lf file=LF_mix_CR
not ok 1021 - checkout attr=auto ident aeol=crlf core.autocrlf=input core.eol=lf file=LF_nul
not ok 1022 - ls-files --eol attr= ident aeol= core.autocrlf=false core.eol=lf
not ok 1023 - checkout attr= ident aeol= core.autocrlf=false core.eol=lf file=LF
not ok 1024 - checkout attr= ident aeol= core.autocrlf=false core.eol=lf file=CRLF
not ok 1025 - checkout attr= ident aeol= core.autocrlf=false core.eol=lf file=CRLF_mix_LF
not ok 1026 - checkout attr= ident aeol= core.autocrlf=false core.eol=lf file=LF_mix_CR
not ok 1027 - checkout attr= ident aeol= core.autocrlf=false core.eol=lf file=LF_nul
not ok 1028 - ls-files --eol attr= ident aeol= core.autocrlf=true core.eol=lf
not ok 1029 - checkout attr= ident aeol= core.autocrlf=true core.eol=lf file=LF
not ok 1030 - checkout attr= ident aeol= core.autocrlf=true core.eol=lf file=CRLF
not ok 1031 - checkout attr= ident aeol= core.autocrlf=true core.eol=lf file=CRLF_mix_LF
not ok 1032 - checkout attr= ident aeol= core.autocrlf=true core.eol=lf file=LF_mix_CR
not ok 1033 - checkout attr= ident aeol= core.autocrlf=true core.eol=lf file=LF_nul
not ok 1034 - ls-files --eol attr=auto ident aeol= core.autocrlf=true core.eol=lf
not ok 1035 - checkout attr=auto ident aeol= core.autocrlf=true core.eol=lf file=LF
not ok 1036 - checkout attr=auto ident aeol= core.autocrlf=true core.eol=lf file=CRLF
not ok 1037 - checkout attr=auto ident aeol= core.autocrlf=true core.eol=lf file=CRLF_mix_LF
not ok 1038 - checkout attr=auto ident aeol= core.autocrlf=true core.eol=lf file=LF_mix_CR
not ok 1039 - checkout attr=auto ident aeol= core.autocrlf=true core.eol=lf file=LF_nul
not ok 1040 - ls-files --eol attr=text ident aeol= core.autocrlf=true core.eol=lf
not ok 1041 - checkout attr=text ident aeol= core.autocrlf=true core.eol=lf file=LF
not ok 1042 - checkout attr=text ident aeol= core.autocrlf=true core.eol=lf file=CRLF
not ok 1043 - checkout attr=text ident aeol= core.autocrlf=true core.eol=lf file=CRLF_mix_LF
not ok 1044 - checkout attr=text ident aeol= core.autocrlf=true core.eol=lf file=LF_mix_CR
not ok 1045 - checkout attr=text ident aeol= core.autocrlf=true core.eol=lf file=LF_nul
not ok 1046 - ls-files --eol attr=text ident aeol= core.autocrlf=input core.eol=lf
not ok 1047 - checkout attr=text ident aeol= core.autocrlf=input core.eol=lf file=LF
not ok 1048 - checkout attr=text ident aeol= core.autocrlf=input core.eol=lf file=CRLF
not ok 1049 - checkout attr=text ident aeol= core.autocrlf=input core.eol=lf file=CRLF_mix_LF
not ok 1050 - checkout attr=text ident aeol= core.autocrlf=input core.eol=lf file=LF_mix_CR
not ok 1051 - checkout attr=text ident aeol= core.autocrlf=input core.eol=lf file=LF_nul
not ok 1052 - ls-files --eol attr=auto ident aeol= core.autocrlf=input core.eol=lf
not ok 1053 - checkout attr=auto ident aeol= core.autocrlf=input core.eol=lf file=LF
not ok 1054 - checkout attr=auto ident aeol= core.autocrlf=input core.eol=lf file=CRLF
not ok 1055 - checkout attr=auto ident aeol= core.autocrlf=input core.eol=lf file=CRLF_mix_LF
not ok 1056 - checkout attr=auto ident aeol= core.autocrlf=input core.eol=lf file=LF_mix_CR
not ok 1057 - checkout attr=auto ident aeol= core.autocrlf=input core.eol=lf file=LF_nul
not ok 1058 - ls-files --eol attr=-text ident aeol= core.autocrlf=true core.eol=crlf
not ok 1059 - checkout attr=-text ident aeol= core.autocrlf=true core.eol=crlf file=LF
not ok 1060 - checkout attr=-text ident aeol= core.autocrlf=true core.eol=crlf file=CRLF
not ok 1061 - checkout attr=-text ident aeol= core.autocrlf=true core.eol=crlf file=CRLF_mix_LF
not ok 1062 - checkout attr=-text ident aeol= core.autocrlf=true core.eol=crlf file=LF_mix_CR
not ok 1063 - checkout attr=-text ident aeol= core.autocrlf=true core.eol=crlf file=LF_nul
not ok 1064 - ls-files --eol attr=-text ident aeol=lf core.autocrlf=true core.eol=crlf
not ok 1065 - checkout attr=-text ident aeol=lf core.autocrlf=true core.eol=crlf file=LF
not ok 1066 - checkout attr=-text ident aeol=lf core.autocrlf=true core.eol=crlf file=CRLF
not ok 1067 - checkout attr=-text ident aeol=lf core.autocrlf=true core.eol=crlf file=CRLF_mix_LF
not ok 1068 - checkout attr=-text ident aeol=lf core.autocrlf=true core.eol=crlf file=LF_mix_CR
not ok 1069 - checkout attr=-text ident aeol=lf core.autocrlf=true core.eol=crlf file=LF_nul
not ok 1070 - ls-files --eol attr=-text ident aeol=crlf core.autocrlf=true core.eol=crlf
not ok 1071 - checkout attr=-text ident aeol=crlf core.autocrlf=true core.eol=crlf file=LF
not ok 1072 - checkout attr=-text ident aeol=crlf core.autocrlf=true core.eol=crlf file=CRLF
not ok 1073 - checkout attr=-text ident aeol=crlf core.autocrlf=true core.eol=crlf file=CRLF_mix_LF
not ok 1074 - checkout attr=-text ident aeol=crlf core.autocrlf=true core.eol=crlf file=LF_mix_CR
not ok 1075 - checkout attr=-text ident aeol=crlf core.autocrlf=true core.eol=crlf file=LF_nul
not ok 1076 - ls-files --eol attr=text ident aeol=lf core.autocrlf=true core.eol=crlf
not ok 1077 - checkout attr=text ident aeol=lf core.autocrlf=true core.eol=crlf file=LF
not ok 1078 - checkout attr=text ident aeol=lf core.autocrlf=true core.eol=crlf file=CRLF
not ok 1079 - checkout attr=text ident aeol=lf core.autocrlf=true core.eol=crlf file=CRLF_mix_LF
not ok 1080 - checkout attr=text ident aeol=lf core.autocrlf=true core.eol=crlf file=LF_mix_CR
not ok 1081 - checkout attr=text ident aeol=lf core.autocrlf=true core.eol=crlf file=LF_nul
not ok 1082 - ls-files --eol attr=text ident aeol=crlf core.autocrlf=true core.eol=crlf
not ok 1083 - checkout attr=text ident aeol=crlf core.autocrlf=true core.eol=crlf file=LF
not ok 1084 - checkout attr=text ident aeol=crlf core.autocrlf=true core.eol=crlf file=CRLF
not ok 1085 - checkout attr=text ident aeol=crlf core.autocrlf=true core.eol=crlf file=CRLF_mix_LF
not ok 1086 - checkout attr=text ident aeol=crlf core.autocrlf=true core.eol=crlf file=LF_mix_CR
not ok 1087 - checkout attr=text ident aeol=crlf core.autocrlf=true core.eol=crlf file=LF_nul
not ok 1088 - ls-files --eol attr=auto ident aeol=lf core.autocrlf=true core.eol=crlf
not ok 1089 - checkout attr=auto ident aeol=lf core.autocrlf=true core.eol=crlf file=LF
not ok 1090 - checkout attr=auto ident aeol=lf core.autocrlf=true core.eol=crlf file=CRLF
not ok 1091 - checkout attr=auto ident aeol=lf core.autocrlf=true core.eol=crlf file=CRLF_mix_LF
not ok 1092 - checkout attr=auto ident aeol=lf core.autocrlf=true core.eol=crlf file=LF_mix_CR
not ok 1093 - checkout attr=auto ident aeol=lf core.autocrlf=true core.eol=crlf file=LF_nul
not ok 1094 - ls-files --eol attr=auto ident aeol=crlf core.autocrlf=true core.eol=crlf
not ok 1095 - checkout attr=auto ident aeol=crlf core.autocrlf=true core.eol=crlf file=LF
not ok 1096 - checkout attr=auto ident aeol=crlf core.autocrlf=true core.eol=crlf file=CRLF
not ok 1097 - checkout attr=auto ident aeol=crlf core.autocrlf=true core.eol=crlf file=CRLF_mix_LF
not ok 1098 - checkout attr=auto ident aeol=crlf core.autocrlf=true core.eol=crlf file=LF_mix_CR
not ok 1099 - checkout attr=auto ident aeol=crlf core.autocrlf=true core.eol=crlf file=LF_nul
not ok 1100 - ls-files --eol attr=-text ident aeol= core.autocrlf=false core.eol=crlf
not ok 1101 - checkout attr=-text ident aeol= core.autocrlf=false core.eol=crlf file=LF
not ok 1102 - checkout attr=-text ident aeol= core.autocrlf=false core.eol=crlf file=CRLF
not ok 1103 - checkout attr=-text ident aeol= core.autocrlf=false core.eol=crlf file=CRLF_mix_LF
not ok 1104 - checkout attr=-text ident aeol= core.autocrlf=false core.eol=crlf file=LF_mix_CR
not ok 1105 - checkout attr=-text ident aeol= core.autocrlf=false core.eol=crlf file=LF_nul
not ok 1106 - ls-files --eol attr=-text ident aeol=lf core.autocrlf=false core.eol=crlf
not ok 1107 - checkout attr=-text ident aeol=lf core.autocrlf=false core.eol=crlf file=LF
not ok 1108 - checkout attr=-text ident aeol=lf core.autocrlf=false core.eol=crlf file=CRLF
not ok 1109 - checkout attr=-text ident aeol=lf core.autocrlf=false core.eol=crlf file=CRLF_mix_LF
not ok 1110 - checkout attr=-text ident aeol=lf core.autocrlf=false core.eol=crlf file=LF_mix_CR
not ok 1111 - checkout attr=-text ident aeol=lf core.autocrlf=false core.eol=crlf file=LF_nul
not ok 1112 - ls-files --eol attr=-text ident aeol=crlf core.autocrlf=false core.eol=crlf
not ok 1113 - checkout attr=-text ident aeol=crlf core.autocrlf=false core.eol=crlf file=LF
not ok 1114 - checkout attr=-text ident aeol=crlf core.autocrlf=false core.eol=crlf file=CRLF
not ok 1115 - checkout attr=-text ident aeol=crlf core.autocrlf=false core.eol=crlf file=CRLF_mix_LF
not ok 1116 - checkout attr=-text ident aeol=crlf core.autocrlf=false core.eol=crlf file=LF_mix_CR
not ok 1117 - checkout attr=-text ident aeol=crlf core.autocrlf=false core.eol=crlf file=LF_nul
not ok 1118 - ls-files --eol attr=text ident aeol=lf core.autocrlf=false core.eol=crlf
not ok 1119 - checkout attr=text ident aeol=lf core.autocrlf=false core.eol=crlf file=LF
not ok 1120 - checkout attr=text ident aeol=lf core.autocrlf=false core.eol=crlf file=CRLF
not ok 1121 - checkout attr=text ident aeol=lf core.autocrlf=false core.eol=crlf file=CRLF_mix_LF
not ok 1122 - checkout attr=text ident aeol=lf core.autocrlf=false core.eol=crlf file=LF_mix_CR
not ok 1123 - checkout attr=text ident aeol=lf core.autocrlf=false core.eol=crlf file=LF_nul
not ok 1124 - ls-files --eol attr=text ident aeol=crlf core.autocrlf=false core.eol=crlf
not ok 1125 - checkout attr=text ident aeol=crlf core.autocrlf=false core.eol=crlf file=LF
not ok 1126 - checkout attr=text ident aeol=crlf core.autocrlf=false core.eol=crlf file=CRLF
not ok 1127 - checkout attr=text ident aeol=crlf core.autocrlf=false core.eol=crlf file=CRLF_mix_LF
not ok 1128 - checkout attr=text ident aeol=crlf core.autocrlf=false core.eol=crlf file=LF_mix_CR
not ok 1129 - checkout attr=text ident aeol=crlf core.autocrlf=false core.eol=crlf file=LF_nul
not ok 1130 - ls-files --eol attr=auto ident aeol=lf core.autocrlf=false core.eol=crlf
not ok 1131 - checkout attr=auto ident aeol=lf core.autocrlf=false core.eol=crlf file=LF
not ok 1132 - checkout attr=auto ident aeol=lf core.autocrlf=false core.eol=crlf file=CRLF
not ok 1133 - checkout attr=auto ident aeol=lf core.autocrlf=false core.eol=crlf file=CRLF_mix_LF
not ok 1134 - checkout attr=auto ident aeol=lf core.autocrlf=false core.eol=crlf file=LF_mix_CR
not ok 1135 - checkout attr=auto ident aeol=lf core.autocrlf=false core.eol=crlf file=LF_nul
not ok 1136 - ls-files --eol attr=auto ident aeol=crlf core.autocrlf=false core.eol=crlf
not ok 1137 - checkout attr=auto ident aeol=crlf core.autocrlf=false core.eol=crlf file=LF
not ok 1138 - checkout attr=auto ident aeol=crlf core.autocrlf=false core.eol=crlf file=CRLF
not ok 1139 - checkout attr=auto ident aeol=crlf core.autocrlf=false core.eol=crlf file=CRLF_mix_LF
not ok 1140 - checkout attr=auto ident aeol=crlf core.autocrlf=false core.eol=crlf file=LF_mix_CR
not ok 1141 - checkout attr=auto ident aeol=crlf core.autocrlf=false core.eol=crlf file=LF_nul
not ok 1142 - ls-files --eol attr=-text ident aeol= core.autocrlf=input core.eol=crlf
not ok 1143 - checkout attr=-text ident aeol= core.autocrlf=input core.eol=crlf file=LF
not ok 1144 - checkout attr=-text ident aeol= core.autocrlf=input core.eol=crlf file=CRLF
not ok 1145 - checkout attr=-text ident aeol= core.autocrlf=input core.eol=crlf file=CRLF_mix_LF
not ok 1146 - checkout attr=-text ident aeol= core.autocrlf=input core.eol=crlf file=LF_mix_CR
not ok 1147 - checkout attr=-text ident aeol= core.autocrlf=input core.eol=crlf file=LF_nul
not ok 1148 - ls-files --eol attr=-text ident aeol=lf core.autocrlf=input core.eol=crlf
not ok 1149 - checkout attr=-text ident aeol=lf core.autocrlf=input core.eol=crlf file=LF
not ok 1150 - checkout attr=-text ident aeol=lf core.autocrlf=input core.eol=crlf file=CRLF
not ok 1151 - checkout attr=-text ident aeol=lf core.autocrlf=input core.eol=crlf file=CRLF_mix_LF
not ok 1152 - checkout attr=-text ident aeol=lf core.autocrlf=input core.eol=crlf file=LF_mix_CR
not ok 1153 - checkout attr=-text ident aeol=lf core.autocrlf=input core.eol=crlf file=LF_nul
not ok 1154 - ls-files --eol attr=-text ident aeol=crlf core.autocrlf=input core.eol=crlf
not ok 1155 - checkout attr=-text ident aeol=crlf core.autocrlf=input core.eol=crlf file=LF
not ok 1156 - checkout attr=-text ident aeol=crlf core.autocrlf=input core.eol=crlf file=CRLF
not ok 1157 - checkout attr=-text ident aeol=crlf core.autocrlf=input core.eol=crlf file=CRLF_mix_LF
not ok 1158 - checkout attr=-text ident aeol=crlf core.autocrlf=input core.eol=crlf file=LF_mix_CR
not ok 1159 - checkout attr=-text ident aeol=crlf core.autocrlf=input core.eol=crlf file=LF_nul
not ok 1160 - ls-files --eol attr=text ident aeol=lf core.autocrlf=input core.eol=crlf
not ok 1161 - checkout attr=text ident aeol=lf core.autocrlf=input core.eol=crlf file=LF
not ok 1162 - checkout attr=text ident aeol=lf core.autocrlf=input core.eol=crlf file=CRLF
not ok 1163 - checkout attr=text ident aeol=lf core.autocrlf=input core.eol=crlf file=CRLF_mix_LF
not ok 1164 - checkout attr=text ident aeol=lf core.autocrlf=input core.eol=crlf file=LF_mix_CR
not ok 1165 - checkout attr=text ident aeol=lf core.autocrlf=input core.eol=crlf file=LF_nul
not ok 1166 - ls-files --eol attr=text ident aeol=crlf core.autocrlf=input core.eol=crlf
not ok 1167 - checkout attr=text ident aeol=crlf core.autocrlf=input core.eol=crlf file=LF
not ok 1168 - checkout attr=text ident aeol=crlf core.autocrlf=input core.eol=crlf file=CRLF
not ok 1169 - checkout attr=text ident aeol=crlf core.autocrlf=input core.eol=crlf file=CRLF_mix_LF
not ok 1170 - checkout attr=text ident aeol=crlf core.autocrlf=input core.eol=crlf file=LF_mix_CR
not ok 1171 - checkout attr=text ident aeol=crlf core.autocrlf=input core.eol=crlf file=LF_nul
not ok 1172 - ls-files --eol attr=auto ident aeol=lf core.autocrlf=input core.eol=crlf
not ok 1173 - checkout attr=auto ident aeol=lf core.autocrlf=input core.eol=crlf file=LF
not ok 1174 - checkout attr=auto ident aeol=lf core.autocrlf=input core.eol=crlf file=CRLF
not ok 1175 - checkout attr=auto ident aeol=lf core.autocrlf=input core.eol=crlf file=CRLF_mix_LF
not ok 1176 - checkout attr=auto ident aeol=lf core.autocrlf=input core.eol=crlf file=LF_mix_CR
not ok 1177 - checkout attr=auto ident aeol=lf core.autocrlf=input core.eol=crlf file=LF_nul
not ok 1178 - ls-files --eol attr=auto ident aeol=crlf core.autocrlf=input core.eol=crlf
not ok 1179 - checkout attr=auto ident aeol=crlf core.autocrlf=input core.eol=crlf file=LF
not ok 1180 - checkout attr=auto ident aeol=crlf core.autocrlf=input core.eol=crlf file=CRLF
not ok 1181 - checkout attr=auto ident aeol=crlf core.autocrlf=input core.eol=crlf file=CRLF_mix_LF
not ok 1182 - checkout attr=auto ident aeol=crlf core.autocrlf=input core.eol=crlf file=LF_mix_CR
not ok 1183 - checkout attr=auto ident aeol=crlf core.autocrlf=input core.eol=crlf file=LF_nul
not ok 1184 - ls-files --eol attr= ident aeol= core.autocrlf=false core.eol=crlf
not ok 1185 - checkout attr= ident aeol= core.autocrlf=false core.eol=crlf file=LF
not ok 1186 - checkout attr= ident aeol= core.autocrlf=false core.eol=crlf file=CRLF
not ok 1187 - checkout attr= ident aeol= core.autocrlf=false core.eol=crlf file=CRLF_mix_LF
not ok 1188 - checkout attr= ident aeol= core.autocrlf=false core.eol=crlf file=LF_mix_CR
not ok 1189 - checkout attr= ident aeol= core.autocrlf=false core.eol=crlf file=LF_nul
not ok 1190 - ls-files --eol attr= ident aeol= core.autocrlf=true core.eol=crlf
not ok 1191 - checkout attr= ident aeol= core.autocrlf=true core.eol=crlf file=LF
not ok 1192 - checkout attr= ident aeol= core.autocrlf=true core.eol=crlf file=CRLF
not ok 1193 - checkout attr= ident aeol= core.autocrlf=true core.eol=crlf file=CRLF_mix_LF
not ok 1194 - checkout attr= ident aeol= core.autocrlf=true core.eol=crlf file=LF_mix_CR
not ok 1195 - checkout attr= ident aeol= core.autocrlf=true core.eol=crlf file=LF_nul
not ok 1196 - ls-files --eol attr=auto ident aeol= core.autocrlf=true core.eol=crlf
not ok 1197 - checkout attr=auto ident aeol= core.autocrlf=true core.eol=crlf file=LF
not ok 1198 - checkout attr=auto ident aeol= core.autocrlf=true core.eol=crlf file=CRLF
not ok 1199 - checkout attr=auto ident aeol= core.autocrlf=true core.eol=crlf file=CRLF_mix_LF
not ok 1200 - checkout attr=auto ident aeol= core.autocrlf=true core.eol=crlf file=LF_mix_CR
not ok 1201 - checkout attr=auto ident aeol= core.autocrlf=true core.eol=crlf file=LF_nul
not ok 1202 - ls-files --eol attr=text ident aeol= core.autocrlf=true core.eol=crlf
not ok 1203 - checkout attr=text ident aeol= core.autocrlf=true core.eol=crlf file=LF
not ok 1204 - checkout attr=text ident aeol= core.autocrlf=true core.eol=crlf file=CRLF
not ok 1205 - checkout attr=text ident aeol= core.autocrlf=true core.eol=crlf file=CRLF_mix_LF
not ok 1206 - checkout attr=text ident aeol= core.autocrlf=true core.eol=crlf file=LF_mix_CR
not ok 1207 - checkout attr=text ident aeol= core.autocrlf=true core.eol=crlf file=LF_nul
not ok 1208 - ls-files --eol attr=text ident aeol= core.autocrlf=input core.eol=crlf
not ok 1209 - checkout attr=text ident aeol= core.autocrlf=input core.eol=crlf file=LF
not ok 1210 - checkout attr=text ident aeol= core.autocrlf=input core.eol=crlf file=CRLF
not ok 1211 - checkout attr=text ident aeol= core.autocrlf=input core.eol=crlf file=CRLF_mix_LF
not ok 1212 - checkout attr=text ident aeol= core.autocrlf=input core.eol=crlf file=LF_mix_CR
not ok 1213 - checkout attr=text ident aeol= core.autocrlf=input core.eol=crlf file=LF_nul
not ok 1214 - ls-files --eol attr=auto ident aeol= core.autocrlf=input core.eol=crlf
not ok 1215 - checkout attr=auto ident aeol= core.autocrlf=input core.eol=crlf file=LF
not ok 1216 - checkout attr=auto ident aeol= core.autocrlf=input core.eol=crlf file=CRLF
not ok 1217 - checkout attr=auto ident aeol= core.autocrlf=input core.eol=crlf file=CRLF_mix_LF
not ok 1218 - checkout attr=auto ident aeol= core.autocrlf=input core.eol=crlf file=LF_mix_CR
not ok 1219 - checkout attr=auto ident aeol= core.autocrlf=input core.eol=crlf file=LF_nul
not ok 1220 - ls-files --eol attr=-text ident aeol= core.autocrlf=true core.eol=native
not ok 1221 - checkout attr=-text ident aeol= core.autocrlf=true core.eol=native file=LF
not ok 1222 - checkout attr=-text ident aeol= core.autocrlf=true core.eol=native file=CRLF
not ok 1223 - checkout attr=-text ident aeol= core.autocrlf=true core.eol=native file=CRLF_mix_LF
not ok 1224 - checkout attr=-text ident aeol= core.autocrlf=true core.eol=native file=LF_mix_CR
not ok 1225 - checkout attr=-text ident aeol= core.autocrlf=true core.eol=native file=LF_nul
not ok 1226 - ls-files --eol attr=-text ident aeol=lf core.autocrlf=true core.eol=native
not ok 1227 - checkout attr=-text ident aeol=lf core.autocrlf=true core.eol=native file=LF
not ok 1228 - checkout attr=-text ident aeol=lf core.autocrlf=true core.eol=native file=CRLF
not ok 1229 - checkout attr=-text ident aeol=lf core.autocrlf=true core.eol=native file=CRLF_mix_LF
not ok 1230 - checkout attr=-text ident aeol=lf core.autocrlf=true core.eol=native file=LF_mix_CR
not ok 1231 - checkout attr=-text ident aeol=lf core.autocrlf=true core.eol=native file=LF_nul
not ok 1232 - ls-files --eol attr=-text ident aeol=crlf core.autocrlf=true core.eol=native
not ok 1233 - checkout attr=-text ident aeol=crlf core.autocrlf=true core.eol=native file=LF
not ok 1234 - checkout attr=-text ident aeol=crlf core.autocrlf=true core.eol=native file=CRLF
not ok 1235 - checkout attr=-text ident aeol=crlf core.autocrlf=true core.eol=native file=CRLF_mix_LF
not ok 1236 - checkout attr=-text ident aeol=crlf core.autocrlf=true core.eol=native file=LF_mix_CR
not ok 1237 - checkout attr=-text ident aeol=crlf core.autocrlf=true core.eol=native file=LF_nul
not ok 1238 - ls-files --eol attr=text ident aeol=lf core.autocrlf=true core.eol=native
not ok 1239 - checkout attr=text ident aeol=lf core.autocrlf=true core.eol=native file=LF
not ok 1240 - checkout attr=text ident aeol=lf core.autocrlf=true core.eol=native file=CRLF
not ok 1241 - checkout attr=text ident aeol=lf core.autocrlf=true core.eol=native file=CRLF_mix_LF
not ok 1242 - checkout attr=text ident aeol=lf core.autocrlf=true core.eol=native file=LF_mix_CR
not ok 1243 - checkout attr=text ident aeol=lf core.autocrlf=true core.eol=native file=LF_nul
not ok 1244 - ls-files --eol attr=text ident aeol=crlf core.autocrlf=true core.eol=native
not ok 1245 - checkout attr=text ident aeol=crlf core.autocrlf=true core.eol=native file=LF
not ok 1246 - checkout attr=text ident aeol=crlf core.autocrlf=true core.eol=native file=CRLF
not ok 1247 - checkout attr=text ident aeol=crlf core.autocrlf=true core.eol=native file=CRLF_mix_LF
not ok 1248 - checkout attr=text ident aeol=crlf core.autocrlf=true core.eol=native file=LF_mix_CR
not ok 1249 - checkout attr=text ident aeol=crlf core.autocrlf=true core.eol=native file=LF_nul
not ok 1250 - ls-files --eol attr=auto ident aeol=lf core.autocrlf=true core.eol=native
not ok 1251 - checkout attr=auto ident aeol=lf core.autocrlf=true core.eol=native file=LF
not ok 1252 - checkout attr=auto ident aeol=lf core.autocrlf=true core.eol=native file=CRLF
not ok 1253 - checkout attr=auto ident aeol=lf core.autocrlf=true core.eol=native file=CRLF_mix_LF
not ok 1254 - checkout attr=auto ident aeol=lf core.autocrlf=true core.eol=native file=LF_mix_CR
not ok 1255 - checkout attr=auto ident aeol=lf core.autocrlf=true core.eol=native file=LF_nul
not ok 1256 - ls-files --eol attr=auto ident aeol=crlf core.autocrlf=true core.eol=native
not ok 1257 - checkout attr=auto ident aeol=crlf core.autocrlf=true core.eol=native file=LF
not ok 1258 - checkout attr=auto ident aeol=crlf core.autocrlf=true core.eol=native file=CRLF
not ok 1259 - checkout attr=auto ident aeol=crlf core.autocrlf=true core.eol=native file=CRLF_mix_LF
not ok 1260 - checkout attr=auto ident aeol=crlf core.autocrlf=true core.eol=native file=LF_mix_CR
not ok 1261 - checkout attr=auto ident aeol=crlf core.autocrlf=true core.eol=native file=LF_nul
not ok 1262 - ls-files --eol attr=-text ident aeol= core.autocrlf=false core.eol=native
not ok 1263 - checkout attr=-text ident aeol= core.autocrlf=false core.eol=native file=LF
not ok 1264 - checkout attr=-text ident aeol= core.autocrlf=false core.eol=native file=CRLF
not ok 1265 - checkout attr=-text ident aeol= core.autocrlf=false core.eol=native file=CRLF_mix_LF
not ok 1266 - checkout attr=-text ident aeol= core.autocrlf=false core.eol=native file=LF_mix_CR
not ok 1267 - checkout attr=-text ident aeol= core.autocrlf=false core.eol=native file=LF_nul
not ok 1268 - ls-files --eol attr=-text ident aeol=lf core.autocrlf=false core.eol=native
not ok 1269 - checkout attr=-text ident aeol=lf core.autocrlf=false core.eol=native file=LF
not ok 1270 - checkout attr=-text ident aeol=lf core.autocrlf=false core.eol=native file=CRLF
not ok 1271 - checkout attr=-text ident aeol=lf core.autocrlf=false core.eol=native file=CRLF_mix_LF
not ok 1272 - checkout attr=-text ident aeol=lf core.autocrlf=false core.eol=native file=LF_mix_CR
not ok 1273 - checkout attr=-text ident aeol=lf core.autocrlf=false core.eol=native file=LF_nul
not ok 1274 - ls-files --eol attr=-text ident aeol=crlf core.autocrlf=false core.eol=native
not ok 1275 - checkout attr=-text ident aeol=crlf core.autocrlf=false core.eol=native file=LF
not ok 1276 - checkout attr=-text ident aeol=crlf core.autocrlf=false core.eol=native file=CRLF
not ok 1277 - checkout attr=-text ident aeol=crlf core.autocrlf=false core.eol=native file=CRLF_mix_LF
not ok 1278 - checkout attr=-text ident aeol=crlf core.autocrlf=false core.eol=native file=LF_mix_CR
not ok 1279 - checkout attr=-text ident aeol=crlf core.autocrlf=false core.eol=native file=LF_nul
not ok 1280 - ls-files --eol attr=text ident aeol=lf core.autocrlf=false core.eol=native
not ok 1281 - checkout attr=text ident aeol=lf core.autocrlf=false core.eol=native file=LF
not ok 1282 - checkout attr=text ident aeol=lf core.autocrlf=false core.eol=native file=CRLF
not ok 1283 - checkout attr=text ident aeol=lf core.autocrlf=false core.eol=native file=CRLF_mix_LF
not ok 1284 - checkout attr=text ident aeol=lf core.autocrlf=false core.eol=native file=LF_mix_CR
not ok 1285 - checkout attr=text ident aeol=lf core.autocrlf=false core.eol=native file=LF_nul
not ok 1286 - ls-files --eol attr=text ident aeol=crlf core.autocrlf=false core.eol=native
not ok 1287 - checkout attr=text ident aeol=crlf core.autocrlf=false core.eol=native file=LF
not ok 1288 - checkout attr=text ident aeol=crlf core.autocrlf=false core.eol=native file=CRLF
not ok 1289 - checkout attr=text ident aeol=crlf core.autocrlf=false core.eol=native file=CRLF_mix_LF
not ok 1290 - checkout attr=text ident aeol=crlf core.autocrlf=false core.eol=native file=LF_mix_CR
not ok 1291 - checkout attr=text ident aeol=crlf core.autocrlf=false core.eol=native file=LF_nul
not ok 1292 - ls-files --eol attr=auto ident aeol=lf core.autocrlf=false core.eol=native
not ok 1293 - checkout attr=auto ident aeol=lf core.autocrlf=false core.eol=native file=LF
not ok 1294 - checkout attr=auto ident aeol=lf core.autocrlf=false core.eol=native file=CRLF
not ok 1295 - checkout attr=auto ident aeol=lf core.autocrlf=false core.eol=native file=CRLF_mix_LF
not ok 1296 - checkout attr=auto ident aeol=lf core.autocrlf=false core.eol=native file=LF_mix_CR
not ok 1297 - checkout attr=auto ident aeol=lf core.autocrlf=false core.eol=native file=LF_nul
not ok 1298 - ls-files --eol attr=auto ident aeol=crlf core.autocrlf=false core.eol=native
not ok 1299 - checkout attr=auto ident aeol=crlf core.autocrlf=false core.eol=native file=LF
not ok 1300 - checkout attr=auto ident aeol=crlf core.autocrlf=false core.eol=native file=CRLF
not ok 1301 - checkout attr=auto ident aeol=crlf core.autocrlf=false core.eol=native file=CRLF_mix_LF
not ok 1302 - checkout attr=auto ident aeol=crlf core.autocrlf=false core.eol=native file=LF_mix_CR
not ok 1303 - checkout attr=auto ident aeol=crlf core.autocrlf=false core.eol=native file=LF_nul
not ok 1304 - ls-files --eol attr=-text ident aeol= core.autocrlf=input core.eol=native
not ok 1305 - checkout attr=-text ident aeol= core.autocrlf=input core.eol=native file=LF
not ok 1306 - checkout attr=-text ident aeol= core.autocrlf=input core.eol=native file=CRLF
not ok 1307 - checkout attr=-text ident aeol= core.autocrlf=input core.eol=native file=CRLF_mix_LF
not ok 1308 - checkout attr=-text ident aeol= core.autocrlf=input core.eol=native file=LF_mix_CR
not ok 1309 - checkout attr=-text ident aeol= core.autocrlf=input core.eol=native file=LF_nul
not ok 1310 - ls-files --eol attr=-text ident aeol=lf core.autocrlf=input core.eol=native
not ok 1311 - checkout attr=-text ident aeol=lf core.autocrlf=input core.eol=native file=LF
not ok 1312 - checkout attr=-text ident aeol=lf core.autocrlf=input core.eol=native file=CRLF
not ok 1313 - checkout attr=-text ident aeol=lf core.autocrlf=input core.eol=native file=CRLF_mix_LF
not ok 1314 - checkout attr=-text ident aeol=lf core.autocrlf=input core.eol=native file=LF_mix_CR
not ok 1315 - checkout attr=-text ident aeol=lf core.autocrlf=input core.eol=native file=LF_nul
not ok 1316 - ls-files --eol attr=-text ident aeol=crlf core.autocrlf=input core.eol=native
not ok 1317 - checkout attr=-text ident aeol=crlf core.autocrlf=input core.eol=native file=LF
not ok 1318 - checkout attr=-text ident aeol=crlf core.autocrlf=input core.eol=native file=CRLF
not ok 1319 - checkout attr=-text ident aeol=crlf core.autocrlf=input core.eol=native file=CRLF_mix_LF
not ok 1320 - checkout attr=-text ident aeol=crlf core.autocrlf=input core.eol=native file=LF_mix_CR
not ok 1321 - checkout attr=-text ident aeol=crlf core.autocrlf=input core.eol=native file=LF_nul
not ok 1322 - ls-files --eol attr=text ident aeol=lf core.autocrlf=input core.eol=native
not ok 1323 - checkout attr=text ident aeol=lf core.autocrlf=input core.eol=native file=LF
not ok 1324 - checkout attr=text ident aeol=lf core.autocrlf=input core.eol=native file=CRLF
not ok 1325 - checkout attr=text ident aeol=lf core.autocrlf=input core.eol=native file=CRLF_mix_LF
not ok 1326 - checkout attr=text ident aeol=lf core.autocrlf=input core.eol=native file=LF_mix_CR
not ok 1327 - checkout attr=text ident aeol=lf core.autocrlf=input core.eol=native file=LF_nul
not ok 1328 - ls-files --eol attr=text ident aeol=crlf core.autocrlf=input core.eol=native
not ok 1329 - checkout attr=text ident aeol=crlf core.autocrlf=input core.eol=native file=LF
not ok 1330 - checkout attr=text ident aeol=crlf core.autocrlf=input core.eol=native file=CRLF
not ok 1331 - checkout attr=text ident aeol=crlf core.autocrlf=input core.eol=native file=CRLF_mix_LF
not ok 1332 - checkout attr=text ident aeol=crlf core.autocrlf=input core.eol=native file=LF_mix_CR
not ok 1333 - checkout attr=text ident aeol=crlf core.autocrlf=input core.eol=native file=LF_nul
not ok 1334 - ls-files --eol attr=auto ident aeol=lf core.autocrlf=input core.eol=native
not ok 1335 - checkout attr=auto ident aeol=lf core.autocrlf=input core.eol=native file=LF
not ok 1336 - checkout attr=auto ident aeol=lf core.autocrlf=input core.eol=native file=CRLF
not ok 1337 - checkout attr=auto ident aeol=lf core.autocrlf=input core.eol=native file=CRLF_mix_LF
not ok 1338 - checkout attr=auto ident aeol=lf core.autocrlf=input core.eol=native file=LF_mix_CR
not ok 1339 - checkout attr=auto ident aeol=lf core.autocrlf=input core.eol=native file=LF_nul
not ok 1340 - ls-files --eol attr=auto ident aeol=crlf core.autocrlf=input core.eol=native
not ok 1341 - checkout attr=auto ident aeol=crlf core.autocrlf=input core.eol=native file=LF
not ok 1342 - checkout attr=auto ident aeol=crlf core.autocrlf=input core.eol=native file=CRLF
not ok 1343 - checkout attr=auto ident aeol=crlf core.autocrlf=input core.eol=native file=CRLF_mix_LF
not ok 1344 - checkout attr=auto ident aeol=crlf core.autocrlf=input core.eol=native file=LF_mix_CR
not ok 1345 - checkout attr=auto ident aeol=crlf core.autocrlf=input core.eol=native file=LF_nul
not ok 1346 - ls-files --eol attr= ident aeol= core.autocrlf=false core.eol=native
not ok 1347 - checkout attr= ident aeol= core.autocrlf=false core.eol=native file=LF
not ok 1348 - checkout attr= ident aeol= core.autocrlf=false core.eol=native file=CRLF
not ok 1349 - checkout attr= ident aeol= core.autocrlf=false core.eol=native file=CRLF_mix_LF
not ok 1350 - checkout attr= ident aeol= core.autocrlf=false core.eol=native file=LF_mix_CR
not ok 1351 - checkout attr= ident aeol= core.autocrlf=false core.eol=native file=LF_nul
not ok 1352 - ls-files --eol attr= ident aeol= core.autocrlf=true core.eol=native
not ok 1353 - checkout attr= ident aeol= core.autocrlf=true core.eol=native file=LF
not ok 1354 - checkout attr= ident aeol= core.autocrlf=true core.eol=native file=CRLF
not ok 1355 - checkout attr= ident aeol= core.autocrlf=true core.eol=native file=CRLF_mix_LF
not ok 1356 - checkout attr= ident aeol= core.autocrlf=true core.eol=native file=LF_mix_CR
not ok 1357 - checkout attr= ident aeol= core.autocrlf=true core.eol=native file=LF_nul
not ok 1358 - ls-files --eol attr=auto ident aeol= core.autocrlf=true core.eol=native
not ok 1359 - checkout attr=auto ident aeol= core.autocrlf=true core.eol=native file=LF
not ok 1360 - checkout attr=auto ident aeol= core.autocrlf=true core.eol=native file=CRLF
not ok 1361 - checkout attr=auto ident aeol= core.autocrlf=true core.eol=native file=CRLF_mix_LF
not ok 1362 - checkout attr=auto ident aeol= core.autocrlf=true core.eol=native file=LF_mix_CR
not ok 1363 - checkout attr=auto ident aeol= core.autocrlf=true core.eol=native file=LF_nul
not ok 1364 - ls-files --eol attr=text ident aeol= core.autocrlf=true core.eol=native
not ok 1365 - checkout attr=text ident aeol= core.autocrlf=true core.eol=native file=LF
not ok 1366 - checkout attr=text ident aeol= core.autocrlf=true core.eol=native file=CRLF
not ok 1367 - checkout attr=text ident aeol= core.autocrlf=true core.eol=native file=CRLF_mix_LF
not ok 1368 - checkout attr=text ident aeol= core.autocrlf=true core.eol=native file=LF_mix_CR
not ok 1369 - checkout attr=text ident aeol= core.autocrlf=true core.eol=native file=LF_nul
not ok 1370 - ls-files --eol attr=text ident aeol= core.autocrlf=input core.eol=native
not ok 1371 - checkout attr=text ident aeol= core.autocrlf=input core.eol=native file=LF
not ok 1372 - checkout attr=text ident aeol= core.autocrlf=input core.eol=native file=CRLF
not ok 1373 - checkout attr=text ident aeol= core.autocrlf=input core.eol=native file=CRLF_mix_LF
not ok 1374 - checkout attr=text ident aeol= core.autocrlf=input core.eol=native file=LF_mix_CR
not ok 1375 - checkout attr=text ident aeol= core.autocrlf=input core.eol=native file=LF_nul
not ok 1376 - ls-files --eol attr=auto ident aeol= core.autocrlf=input core.eol=native
not ok 1377 - checkout attr=auto ident aeol= core.autocrlf=input core.eol=native file=LF
not ok 1378 - checkout attr=auto ident aeol= core.autocrlf=input core.eol=native file=CRLF
not ok 1379 - checkout attr=auto ident aeol= core.autocrlf=input core.eol=native file=CRLF_mix_LF
not ok 1380 - checkout attr=auto ident aeol= core.autocrlf=input core.eol=native file=LF_mix_CR
not ok 1381 - checkout attr=auto ident aeol= core.autocrlf=input core.eol=native file=LF_nul
not ok 1382 - ls-files --eol attr=text ident aeol= core.autocrlf=false core.eol=crlf
not ok 1383 - checkout attr=text ident aeol= core.autocrlf=false core.eol=crlf file=LF
not ok 1384 - checkout attr=text ident aeol= core.autocrlf=false core.eol=crlf file=CRLF
not ok 1385 - checkout attr=text ident aeol= core.autocrlf=false core.eol=crlf file=CRLF_mix_LF
not ok 1386 - checkout attr=text ident aeol= core.autocrlf=false core.eol=crlf file=LF_mix_CR
not ok 1387 - checkout attr=text ident aeol= core.autocrlf=false core.eol=crlf file=LF_nul
not ok 1388 - ls-files --eol attr=text ident aeol= core.autocrlf=false core.eol=lf
not ok 1389 - checkout attr=text ident aeol= core.autocrlf=false core.eol=lf file=LF
not ok 1390 - checkout attr=text ident aeol= core.autocrlf=false core.eol=lf file=CRLF
not ok 1391 - checkout attr=text ident aeol= core.autocrlf=false core.eol=lf file=CRLF_mix_LF
not ok 1392 - checkout attr=text ident aeol= core.autocrlf=false core.eol=lf file=LF_mix_CR
not ok 1393 - checkout attr=text ident aeol= core.autocrlf=false core.eol=lf file=LF_nul
not ok 1394 - ls-files --eol attr=text ident aeol= core.autocrlf=false core.eol=
not ok 1395 - checkout attr=text ident aeol= core.autocrlf=false core.eol= file=LF
not ok 1396 - checkout attr=text ident aeol= core.autocrlf=false core.eol= file=CRLF
not ok 1397 - checkout attr=text ident aeol= core.autocrlf=false core.eol= file=CRLF_mix_LF
not ok 1398 - checkout attr=text ident aeol= core.autocrlf=false core.eol= file=LF_mix_CR
not ok 1399 - checkout attr=text ident aeol= core.autocrlf=false core.eol= file=LF_nul
not ok 1400 - ls-files --eol attr=text ident aeol= core.autocrlf=false core.eol=native
not ok 1401 - checkout attr=text ident aeol= core.autocrlf=false core.eol=native file=LF
not ok 1402 - checkout attr=text ident aeol= core.autocrlf=false core.eol=native file=CRLF
not ok 1403 - checkout attr=text ident aeol= core.autocrlf=false core.eol=native file=CRLF_mix_LF
not ok 1404 - checkout attr=text ident aeol= core.autocrlf=false core.eol=native file=LF_mix_CR
not ok 1405 - checkout attr=text ident aeol= core.autocrlf=false core.eol=native file=LF_nul
not ok 1406 - ls-files --eol attr=auto ident aeol= core.autocrlf=false core.eol=
not ok 1407 - checkout attr=auto ident aeol= core.autocrlf=false core.eol= file=LF
not ok 1408 - checkout attr=auto ident aeol= core.autocrlf=false core.eol= file=CRLF
not ok 1409 - checkout attr=auto ident aeol= core.autocrlf=false core.eol= file=CRLF_mix_LF
not ok 1410 - checkout attr=auto ident aeol= core.autocrlf=false core.eol= file=LF_mix_CR
not ok 1411 - checkout attr=auto ident aeol= core.autocrlf=false core.eol= file=LF_nul
not ok 1412 - ls-files --eol attr=auto ident aeol= core.autocrlf=false core.eol=native
not ok 1413 - checkout attr=auto ident aeol= core.autocrlf=false core.eol=native file=LF
not ok 1414 - checkout attr=auto ident aeol= core.autocrlf=false core.eol=native file=CRLF
not ok 1415 - checkout attr=auto ident aeol= core.autocrlf=false core.eol=native file=CRLF_mix_LF
not ok 1416 - checkout attr=auto ident aeol= core.autocrlf=false core.eol=native file=LF_mix_CR
not ok 1417 - checkout attr=auto ident aeol= core.autocrlf=false core.eol=native file=LF_nul
not ok 1418 - ls-files --eol -d -z
ok 1 - setup test files
not ok 2 - ensure UTF-8 is stored in Git
not ok 3 - re-encode to UTF-16 on checkout
not ok 4 - check $GIT_DIR/info/attributes support
not ok 5 - check prohibited UTF-16 BOM
not ok 6 - check required UTF-16 BOM
not ok 7 - eol conversion for UTF-16 encoded files on checkout
not ok 8 - check prohibited UTF-32 BOM
not ok 9 - check required UTF-32 BOM
not ok 10 - eol conversion for UTF-32 encoded files on checkout
not ok 11 - check unsupported encodings
not ok 12 - error if encoding round trip is not the same during refresh
not ok 13 - error if encoding garbage is already in Git
not ok 14 - check roundtrip encoding
not ok 1 - long lines without spaces should be unchanged
not ok 2 - lines with spaces at the beginning should be unchanged
not ok 3 - lines with intermediate spaces should be unchanged
not ok 4 - consecutive blank lines should be unified
not ok 5 - only consecutive blank lines should be completely removed
not ok 6 - consecutive blank lines at the beginning should be removed
not ok 7 - consecutive blank lines at the end should be removed
not ok 8 - text without newline at end should end with newline
not ok 9 - text plus spaces without newline at end should end with newline
ok 10 - text plus spaces without newline at end should not show spaces
not ok 11 - text plus spaces without newline should show the correct lines
ok 12 - text plus spaces at end should not show spaces
not ok 13 - text plus spaces at end should be cleaned and newline must remain
not ok 14 - spaces with newline at end should be replaced with empty string
ok 15 - spaces without newline at end should not show spaces
not ok 16 - spaces without newline at end should be replaced with empty string
not ok 17 - consecutive text lines should be unchanged
not ok 18 - strip comments, too
not ok 19 - strip comments with changed comment char
not ok 20 - -c with single line
not ok 21 - -c with single line followed by empty line
not ok 22 - -c with newline only
not ok 23 - --comment-lines with single line
not ok 24 - -c with changed comment char
not ok 25 - -c with comment char defined in .git/config
not ok 26 - avoid SP-HT sequence in commented line
ok 1 - test help
ok 2 - OPT_BOOL() #1
ok 3 - OPT_BOOL() #2
ok 4 - OPT_BOOL() #3
ok 5 - OPT_BOOL() #4
ok 6 - OPT_BOOL() #5
ok 7 - OPT_BOOL() is idempotent #1
ok 8 - OPT_BOOL() is idempotent #2
ok 9 - OPT_BOOL() negation #1
ok 10 - OPT_BOOL() negation #2
ok 11 - OPT_BOOL() no negation #1
ok 12 - OPT_BOOL() no negation #2
ok 13 - OPT_BOOL() positivation
ok 14 - OPT_INT() negative
ok 15 - OPT_MAGNITUDE() simple
ok 16 - OPT_MAGNITUDE() kilo
ok 17 - OPT_MAGNITUDE() mega
ok 18 - OPT_MAGNITUDE() giga
ok 19 - OPT_MAGNITUDE() 3giga
ok 20 - short options
ok 21 - long options
ok 22 - missing required value
ok 23 - intermingled arguments
ok 24 - unambiguously abbreviated option
ok 25 - unambiguously abbreviated option with "="
ok 26 - ambiguously abbreviated option
ok 27 - non ambiguous option (after two options it abbreviates)
ok 28 - detect possible typos
ok 29 - detect possible typos
ok 30 - keep some options as arguments
ok 31 - OPT_DATE() works
ok 32 - OPT_CALLBACK() and OPT_BIT() work
ok 33 - OPT_CALLBACK() and callback errors work
ok 34 - OPT_BIT() and OPT_SET_INT() work
ok 35 - OPT_NEGBIT() and OPT_SET_INT() work
ok 36 - OPT_BIT() works
ok 37 - OPT_NEGBIT() works
ok 38 - OPT_COUNTUP() with PARSE_OPT_NODASH works
ok 39 - OPT_NUMBER_CALLBACK() works
ok 40 - negation of OPT_NONEG flags is not ambiguous
ok 41 - --list keeps list of strings
ok 42 - --no-list resets list
ok 43 - multiple quiet levels
ok 44 - multiple verbose levels
ok 45 - --no-quiet sets --quiet to 0
ok 46 - --no-quiet resets multiple -q to 0
ok 47 - --no-verbose sets verbose to 0
ok 48 - --no-verbose resets multiple verbose to 0
not ok 1 - setup 
not ok 2 - tag --contains <existent_tag>
not ok 3 - tag --contains <inexistent_tag>
not ok 4 - tag --no-contains <existent_tag>
not ok 5 - tag --no-contains <inexistent_tag>
not ok 6 - tag usage error
not ok 7 - branch --contains <existent_commit>
not ok 8 - branch --contains <inexistent_commit>
not ok 9 - branch --no-contains <existent_commit>
not ok 10 - branch --no-contains <inexistent_commit>
not ok 11 - branch usage error
not ok 12 - for-each-ref --contains <existent_object>
not ok 13 - for-each-ref --contains <inexistent_object>
not ok 14 - for-each-ref --no-contains <existent_object>
not ok 15 - for-each-ref --no-contains <inexistent_object>
not ok 16 - for-each-ref usage error
not ok 1 - detection of case insensitive filesystem during repo init
not ok 2 - detection of filesystem w/o symlink support during repo init
not ok 3 - setup case tests
not ok 4 - rename (case change)
not ok 5 - merge (case change)
not ok 6 - add directory (with different case)
not ok 7 - add (with different case) # TODO known breakage
not ok 8 - setup unicode normalization tests
not ok 9 - rename (silent unicode normalization) # TODO known breakage
not ok 10 - merge (silent unicode normalization) # TODO known breakage
ok 1 - setup
not ok 2 - update-index --add beyond symlinks
not ok 3 - add beyond symlinks
not ok 1 - "git -C <path>" runs git from the directory <path>
not ok 2 - "git -C <path>" with an empty <path> is a no-op
not ok 3 - Multiple -C options: "-C dir1 -C dir2" is equivalent to "-C dir1/dir2"
not ok 4 - Effect on --git-dir option: "-C c --git-dir=a.git" is equivalent to "--git-dir c/a.git"
ok 5 - Order should not matter: "--git-dir=a.git -C c" is equivalent to "-C c --git-dir=a.git"
ok 6 - Effect on --work-tree option: "-C c/a.git --work-tree=../a"  is equivalent to "--work-tree=c/a --git-dir=c/a.git"
ok 7 - Order should not matter: "--work-tree=../a -C c/a.git" is equivalent to "-C c/a.git --work-tree=../a"
ok 8 - Effect on --git-dir and --work-tree options - "-C c --git-dir=a.git --work-tree=a" is equivalent to "--git-dir=c/a.git --work-tree=c/a"
ok 9 - Order should not matter: "-C c --git-dir=a.git --work-tree=a" is equivalent to "--git-dir=a.git -C c --work-tree=a"
ok 10 - Order should not matter: "-C c --git-dir=a.git --work-tree=a" is equivalent to "--git-dir=a.git --work-tree=a -C c"
not ok 11 - Relative followed by fullpath: "-C ./here -C /there" is equivalent to "-C /there"
ok 1 - basename
ok 2 - dirname
ok 3 - normalize path:  => 
ok 4 - normalize path: . => 
ok 5 - normalize path: ./ => 
ok 6 - normalize path: ./. => 
ok 7 - normalize path: ./.. => ++failed++
ok 8 - normalize path: ../. => ++failed++
ok 9 - normalize path: ./../.// => ++failed++
ok 10 - normalize path: dir/.. => 
ok 11 - normalize path: dir/sub/../.. => 
ok 12 - normalize path: dir/sub/../../.. => ++failed++
ok 13 - normalize path: dir => dir
ok 14 - normalize path: dir// => dir/
ok 15 - normalize path: ./dir => dir
ok 16 - normalize path: dir/. => dir/
ok 17 - normalize path: dir///./ => dir/
ok 18 - normalize path: dir//sub/.. => dir/
ok 19 - normalize path: dir/sub/../ => dir/
ok 20 - normalize path: dir/sub/../. => dir/
ok 21 - normalize path: dir/s1/../s2/ => dir/s2/
ok 22 - normalize path: d1/s1///s2/..//../s3/ => d1/s3/
ok 23 - normalize path: d1/s1//../s2/../../d2 => d2
ok 24 - normalize path: d1/.../d2 => d1/.../d2
ok 25 - normalize path: d1/..././../d2 => d1/d2
ok 26 - normalize path: / => /
ok 27 - normalize path: // => /
ok 28 - normalize path: /// => /
ok 29 - normalize path: /. => /
ok 30 - normalize path: /./ => /
ok 31 - normalize path: /./.. => ++failed++
ok 32 - normalize path: /../. => ++failed++
ok 33 - normalize path: /./../.// => ++failed++
ok 34 - normalize path: /dir/.. => /
ok 35 - normalize path: /dir/sub/../.. => /
ok 36 - normalize path: /dir/sub/../../.. => ++failed++
ok 37 - normalize path: /dir => /dir
ok 38 - normalize path: /dir// => /dir/
ok 39 - normalize path: /./dir => /dir
ok 40 - normalize path: /dir/. => /dir/
ok 41 - normalize path: /dir///./ => /dir/
ok 42 - normalize path: /dir//sub/.. => /dir/
ok 43 - normalize path: /dir/sub/../ => /dir/
ok 44 - normalize path: //dir/sub/../. => /dir/
ok 45 - normalize path: /dir/s1/../s2/ => /dir/s2/
ok 46 - normalize path: /d1/s1///s2/..//../s3/ => /d1/s3/
ok 47 - normalize path: /d1/s1//../s2/../../d2 => /d2
ok 48 - normalize path: /d1/.../d2 => /d1/.../d2
ok 49 - normalize path: /d1/..././../d2 => /d1/d2
ok 50 - longest ancestor: / / => -1
ok 51 - longest ancestor: /foo / => 0
ok 52 - longest ancestor: /foo /fo => -1
ok 53 - longest ancestor: /foo /foo => -1
ok 54 - longest ancestor: /foo /bar => -1
ok 55 - longest ancestor: /foo /foo/bar => -1
ok 56 - longest ancestor: /foo /foo:/bar => -1
ok 57 - longest ancestor: /foo /:/foo:/bar => 0
ok 58 - longest ancestor: /foo /foo:/:/bar => 0
ok 59 - longest ancestor: /foo /:/bar:/foo => 0
ok 60 - longest ancestor: /foo/bar / => 0
ok 61 - longest ancestor: /foo/bar /fo => -1
ok 62 - longest ancestor: /foo/bar /foo => 4
ok 63 - longest ancestor: /foo/bar /foo/ba => -1
ok 64 - longest ancestor: /foo/bar /:/fo => 0
ok 65 - longest ancestor: /foo/bar /foo:/foo/ba => 4
ok 66 - longest ancestor: /foo/bar /bar => -1
ok 67 - longest ancestor: /foo/bar /fo => -1
ok 68 - longest ancestor: /foo/bar /foo:/bar => 4
ok 69 - longest ancestor: /foo/bar /:/foo:/bar => 4
ok 70 - longest ancestor: /foo/bar /foo:/:/bar => 4
ok 71 - longest ancestor: /foo/bar /:/bar:/fo => 0
ok 72 - longest ancestor: /foo/bar /:/bar => 0
ok 73 - longest ancestor: /foo/bar /foo => 4
ok 74 - longest ancestor: /foo/bar /foo:/bar => 4
ok 75 - longest ancestor: /foo/bar /bar => -1
ok 76 - strip_path_suffix
ok 77 - absolute path rejects the empty string
ok 78 - real path rejects the empty string
ok 79 - real path works on absolute paths 1
ok 80 - real path works on absolute paths 2
ok 81 - real path removes extra leading slashes
ok 82 - real path removes other extra slashes
ok 83 - real path works on symlinks
ok 84 - prefix_path works with absolute paths to work tree symlinks
ok 85 - prefix_path works with only absolute path to work tree
ok 86 - prefix_path rejects absolute path to dir with same beginning as work tree
ok 87 - prefix_path works with absolute path to a symlink to work tree having  same beginning as work tree
ok 88 - relative path: /foo/a/b/c/ /foo/a/b/ => c/
ok 89 - relative path: /foo/a/b/c/ /foo/a/b => c/
ok 90 - relative path: /foo/a//b//c/ ///foo/a/b// => c/
ok 91 - relative path: /foo/a/b /foo/a/b => ./
ok 92 - relative path: /foo/a/b/ /foo/a/b => ./
ok 93 - relative path: /foo/a /foo/a/b => ../
ok 94 - relative path: / /foo/a/b/ => ../../../
ok 95 - relative path: /foo/a/c /foo/a/b/ => ../c
ok 96 - relative path: /foo/a/c /foo/a/b => ../c
ok 97 - relative path: /foo/x/y /foo/a/b/ => ../../x/y
ok 98 - relative path: /foo/a/b <empty> => /foo/a/b
ok 99 - relative path: /foo/a/b <null> => /foo/a/b
ok 100 - relative path: foo/a/b/c/ foo/a/b/ => c/
ok 101 - relative path: foo/a/b/c/ foo/a/b => c/
ok 102 - relative path: foo/a/b//c foo/a//b => c
ok 103 - relative path: foo/a/b/ foo/a/b/ => ./
ok 104 - relative path: foo/a/b/ foo/a/b => ./
ok 105 - relative path: foo/a foo/a/b => ../
ok 106 - relative path: foo/x/y foo/a/b => ../../x/y
ok 107 - relative path: foo/a/c foo/a/b => ../c
ok 108 - relative path: foo/a/b /foo/x/y => foo/a/b
ok 109 - relative path: /foo/a/b foo/x/y => /foo/a/b
ok 110 # skip relative path: d:/a/b D:/a/c => ../b (missing MINGW)
ok 111 # skip relative path: C:/a/b D:/a/c => C:/a/b (missing MINGW)
ok 112 - relative path: foo/a/b <empty> => foo/a/b
ok 113 - relative path: foo/a/b <null> => foo/a/b
ok 114 - relative path: <empty> /foo/a/b => ./
ok 115 - relative path: <empty> <empty> => ./
ok 116 - relative path: <empty> <null> => ./
ok 117 - relative path: <null> <empty> => ./
ok 118 - relative path: <null> <null> => ./
ok 119 - relative path: <null> /foo/a/b => ./
not ok 120 - git-path A=B info/grafts => .git/info/grafts
not ok 121 - git-path GIT_GRAFT_FILE=foo info/grafts => foo
not ok 122 - git-path GIT_GRAFT_FILE=foo info/////grafts => foo
not ok 123 - git-path GIT_INDEX_FILE=foo index => foo
not ok 124 - git-path GIT_INDEX_FILE=foo index/foo => .git/index/foo
not ok 125 - git-path GIT_INDEX_FILE=foo index2 => .git/index2
ok 126 - setup fake objects directory foo
not ok 127 - git-path GIT_OBJECT_DIRECTORY=foo objects => foo
not ok 128 - git-path GIT_OBJECT_DIRECTORY=foo objects/foo => foo/foo
not ok 129 - git-path GIT_OBJECT_DIRECTORY=foo objects2 => .git/objects2
not ok 130 - setup common repository
not ok 131 - git-path GIT_COMMON_DIR=bar index => .git/index
not ok 132 - git-path GIT_COMMON_DIR=bar HEAD => .git/HEAD
not ok 133 - git-path GIT_COMMON_DIR=bar logs/HEAD => .git/logs/HEAD
not ok 134 - git-path GIT_COMMON_DIR=bar logs/refs/bisect/foo => .git/logs/refs/bisect/foo
not ok 135 - git-path GIT_COMMON_DIR=bar logs/refs/bisec/foo => bar/logs/refs/bisec/foo
not ok 136 - git-path GIT_COMMON_DIR=bar logs/refs/bisec => bar/logs/refs/bisec
not ok 137 - git-path GIT_COMMON_DIR=bar logs/refs/bisectfoo => bar/logs/refs/bisectfoo
not ok 138 - git-path GIT_COMMON_DIR=bar objects => bar/objects
not ok 139 - git-path GIT_COMMON_DIR=bar objects/bar => bar/objects/bar
not ok 140 - git-path GIT_COMMON_DIR=bar info/exclude => bar/info/exclude
not ok 141 - git-path GIT_COMMON_DIR=bar info/grafts => bar/info/grafts
not ok 142 - git-path GIT_COMMON_DIR=bar info/sparse-checkout => .git/info/sparse-checkout
not ok 143 - git-path GIT_COMMON_DIR=bar info//sparse-checkout => .git/info//sparse-checkout
not ok 144 - git-path GIT_COMMON_DIR=bar remotes/bar => bar/remotes/bar
not ok 145 - git-path GIT_COMMON_DIR=bar branches/bar => bar/branches/bar
not ok 146 - git-path GIT_COMMON_DIR=bar logs/refs/heads/master => bar/logs/refs/heads/master
not ok 147 - git-path GIT_COMMON_DIR=bar refs/heads/master => bar/refs/heads/master
not ok 148 - git-path GIT_COMMON_DIR=bar refs/bisect/foo => .git/refs/bisect/foo
not ok 149 - git-path GIT_COMMON_DIR=bar hooks/me => bar/hooks/me
not ok 150 - git-path GIT_COMMON_DIR=bar config => bar/config
not ok 151 - git-path GIT_COMMON_DIR=bar packed-refs => bar/packed-refs
not ok 152 - git-path GIT_COMMON_DIR=bar shallow => bar/shallow
not ok 153 - test_submodule_relative_url: ../ ../foo ../submodule => ../../submodule
not ok 154 - test_submodule_relative_url: ../ ../foo/bar ../submodule => ../../foo/submodule
not ok 155 - test_submodule_relative_url: ../ ../foo/submodule ../submodule => ../../foo/submodule
not ok 156 - test_submodule_relative_url: ../ ./foo ../submodule => ../submodule
not ok 157 - test_submodule_relative_url: ../ ./foo/bar ../submodule => ../foo/submodule
not ok 158 - test_submodule_relative_url: ../../../ ../foo/bar ../sub/a/b/c => ../../../../foo/sub/a/b/c
not ok 159 - test_submodule_relative_url: ../ /Users/cmcgee/git/git/t/trash directory.t0060-path-utils/addtest ../repo => /Users/cmcgee/git/git/t/trash directory.t0060-path-utils/repo
not ok 160 - test_submodule_relative_url: ../ foo/bar ../submodule => ../foo/submodule
not ok 161 - test_submodule_relative_url: ../ foo ../submodule => ../submodule
not ok 162 - test_submodule_relative_url: (null) ../foo/bar ../sub/a/b/c => ../foo/sub/a/b/c
not ok 163 - test_submodule_relative_url: (null) ../foo/bar ../sub/a/b/c/ => ../foo/sub/a/b/c
not ok 164 - test_submodule_relative_url: (null) ../foo/bar/ ../sub/a/b/c => ../foo/sub/a/b/c
not ok 165 - test_submodule_relative_url: (null) ../foo/bar ../submodule => ../foo/submodule
not ok 166 - test_submodule_relative_url: (null) ../foo/submodule ../submodule => ../foo/submodule
not ok 167 - test_submodule_relative_url: (null) ../foo ../submodule => ../submodule
not ok 168 - test_submodule_relative_url: (null) ./foo/bar ../submodule => foo/submodule
not ok 169 - test_submodule_relative_url: (null) ./foo ../submodule => submodule
not ok 170 - test_submodule_relative_url: (null) //somewhere else/repo ../subrepo => //somewhere else/subrepo
not ok 171 - test_submodule_relative_url: (null) /Users/cmcgee/git/git/t/trash directory.t0060-path-utils/subsuper_update_r ../subsubsuper_update_r => /Users/cmcgee/git/git/t/trash directory.t0060-path-utils/subsubsuper_update_r
not ok 172 - test_submodule_relative_url: (null) /Users/cmcgee/git/git/t/trash directory.t0060-path-utils/super_update_r2 ../subsuper_update_r => /Users/cmcgee/git/git/t/trash directory.t0060-path-utils/subsuper_update_r
not ok 173 - test_submodule_relative_url: (null) /Users/cmcgee/git/git/t/trash directory.t0060-path-utils/. ../. => /Users/cmcgee/git/git/t/trash directory.t0060-path-utils/.
not ok 174 - test_submodule_relative_url: (null) /Users/cmcgee/git/git/t/trash directory.t0060-path-utils ./. => /Users/cmcgee/git/git/t/trash directory.t0060-path-utils/.
not ok 175 - test_submodule_relative_url: (null) /Users/cmcgee/git/git/t/trash directory.t0060-path-utils/addtest ../repo => /Users/cmcgee/git/git/t/trash directory.t0060-path-utils/repo
not ok 176 - test_submodule_relative_url: (null) /Users/cmcgee/git/git/t/trash directory.t0060-path-utils ./å äö => /Users/cmcgee/git/git/t/trash directory.t0060-path-utils/å äö
not ok 177 - test_submodule_relative_url: (null) /Users/cmcgee/git/git/t/trash directory.t0060-path-utils/. ../submodule => /Users/cmcgee/git/git/t/trash directory.t0060-path-utils/submodule
not ok 178 - test_submodule_relative_url: (null) /Users/cmcgee/git/git/t/trash directory.t0060-path-utils/submodule ../submodule => /Users/cmcgee/git/git/t/trash directory.t0060-path-utils/submodule
not ok 179 - test_submodule_relative_url: (null) /Users/cmcgee/git/git/t/trash directory.t0060-path-utils/home2/../remote ../bundle1 => /Users/cmcgee/git/git/t/trash directory.t0060-path-utils/home2/../bundle1
not ok 180 - test_submodule_relative_url: (null) /Users/cmcgee/git/git/t/trash directory.t0060-path-utils/submodule_update_repo ./. => /Users/cmcgee/git/git/t/trash directory.t0060-path-utils/submodule_update_repo/.
not ok 181 - test_submodule_relative_url: (null) file:///tmp/repo ../subrepo => file:///tmp/subrepo
not ok 182 - test_submodule_relative_url: (null) foo/bar ../submodule => foo/submodule
not ok 183 - test_submodule_relative_url: (null) foo ../submodule => submodule
not ok 184 - test_submodule_relative_url: (null) helper:://hostname/repo ../subrepo => helper:://hostname/subrepo
not ok 185 - test_submodule_relative_url: (null) ssh://hostname/repo ../subrepo => ssh://hostname/subrepo
not ok 186 - test_submodule_relative_url: (null) ssh://hostname:22/repo ../subrepo => ssh://hostname:22/subrepo
not ok 187 - test_submodule_relative_url: (null) user@host:path/to/repo ../subrepo => user@host:path/to/subrepo
not ok 188 - test_submodule_relative_url: (null) user@host:repo ../subrepo => user@host:subrepo
ok 189 - match .gitmodules
ok 1 - start_command reports ENOENT
ok 2 - run_command can run a command
ok 3 - run_command can run a script without a #! line
ok 4 - run_command does not try to execute a directory
ok 5 - run_command passes over non-executable file
ok 6 - run_command reports EACCES
not ok 7 - unreadable directory in PATH
ok 8 - run_command runs in parallel with more jobs available than tasks
ok 9 - run_command runs in parallel with as many jobs as tasks
ok 10 - run_command runs in parallel with more tasks than jobs available
ok 11 - run_command is asked to abort gracefully
ok 12 - run_command outputs 
ok 13 - GIT_TRACE with environment variables
ok 1 - setup
ok 2 - revision walking can be done twice
ok 1 - split foo:bar:baz at :, max -1
ok 2 - split foo:bar:baz at :, max 0
ok 3 - split foo:bar:baz at :, max 1
ok 4 - split foo:bar:baz at :, max 2
ok 5 - split foo:bar: at :, max -1
ok 6 - split  at :, max -1
ok 7 - split : at :, max -1
ok 8 - test filter_string_list
ok 9 - test remove_duplicates
ok 1 - ordered enumeration
ok 2 - ordered enumeration with duplicate suppression
ok 3 - lookup
ok 4 - lookup non-existing entry
ok 5 - lookup with duplicates
ok 6 - lookup non-existing entry with duplicates
ok 7 - lookup with almost duplicate values
ok 8 - lookup with single duplicate value
ok 1 - strcmp_offset(abc, abc)
ok 2 - strcmp_offset(abc, def)
ok 3 - strcmp_offset(abc, abz)
ok 4 - strcmp_offset(abc, abcdef)
ok 1 - character classes (isspace, isalpha etc.)
ok 2 - mktemp to nonexistent directory prints filename
ok 3 - mktemp to unwritable directory prints filename
ok 4 - git_mkstemps_mode does not fail if fd 0 is not open
ok 5 - check for a bug in the regex routines
ok 1 - hello world
ok 2 - 0-length read, send along greeting
ok 3 - read from file descriptor
ok 4 - skip, copy null byte
ok 5 - read null byte
ok 6 - long reads are truncated
ok 7 - long copies are truncated
ok 8 - long binary reads are truncated
not ok 1 - initial commit has cache-tree
not ok 2 - read-tree HEAD establishes cache-tree
not ok 3 - git-add invalidates cache-tree
not ok 4 - git-add in subdir invalidates cache-tree
not ok 5 - git-add in subdir does not invalidate sibling cache-tree
not ok 6 - update-index invalidates cache-tree
not ok 7 - write-tree establishes cache-tree
ok 8 - test-tool scrap-cache-tree works
not ok 9 - second commit has cache-tree
not ok 10 - commit --interactive gives cache-tree on partial commit
not ok 11 - commit in child dir has cache-tree
not ok 12 - reset --hard gives cache-tree
not ok 13 - reset --hard without index gives cache-tree
not ok 14 - checkout gives cache-tree
not ok 15 - checkout -b gives cache-tree
not ok 16 - checkout -B gives cache-tree
not ok 17 - merge --ff-only maintains cache-tree
not ok 18 - merge maintains cache-tree
not ok 19 - partial commit gives cache-tree
ok 20 - no phantom error when switching trees
ok 21 - switching trees does not invalidate shared index
not ok 1 - branch -d @{-1}
not ok 2 - branch -d @{-12} when there is not enough switches yet
not ok 3 - merge @{-1}
not ok 4 - merge @{-1}~1
not ok 5 - merge @{-100} before checking out that many branches yet
not ok 6 - log -g @{-1}
not ok 1 - setup
not ok 2 - @{0} shows current
not ok 3 - @{1} shows old
not ok 4 - @{now} shows current
not ok 5 - @{2001-09-17} (before the first commit) shows old
not ok 6 - silly approxidates work
not ok 7 - notice misspelled upstream
not ok 8 - complain about total nonsense
ok 1 - url scheme
ok 2 - url authority
ok 3 - url port checks
ok 4 - url port normalization
ok 5 - url general escapes
ok 6 - url high-bit escapes
ok 7 - url utf-8 escapes
ok 8 - url username/password escapes
ok 9 - url normalized lengths
ok 10 - url . and .. segments
ok 11 - url equivalents
ok 1 - sanity: $GIT_INTERNAL_GETTEXT_SH_SCHEME is set (to fallthrough)
ok 2 - sanity: $TEXTDOMAIN is git
ok 3 - xgettext sanity: Perl _() strings are not extracted
ok 4 - xgettext sanity: Comment extraction with --add-comments
ok 5 - xgettext sanity: Comment extraction with --add-comments stops at statements
ok 6 # skip sanity: $TEXTDOMAINDIR exists without NO_GETTEXT=YesPlease (missing GETTEXT)
ok 7 # skip sanity: Icelandic locale was compiled (missing GETTEXT)
ok 8 # skip sanity: gettext("") metadata is OK (missing GETTEXT_LOCALE)
ok 9 # skip sanity: gettext(unknown) is passed through (missing GETTEXT_LOCALE)
ok 10 # skip xgettext: C extraction of _() and N_() strings (missing GETTEXT_LOCALE)
ok 11 # skip xgettext: C extraction with %s (missing GETTEXT_LOCALE)
ok 12 # skip xgettext: Shell extraction (missing GETTEXT_LOCALE)
ok 13 # skip xgettext: Shell extraction with $variable (missing GETTEXT_LOCALE)
ok 14 # skip xgettext: Perl extraction (missing GETTEXT_LOCALE)
ok 15 # skip xgettext: Perl extraction with %s (missing GETTEXT_LOCALE)
ok 16 # skip sanity: Some gettext("") data for real locale (missing GETTEXT_LOCALE)
ok 1 - sanity: $GIT_INTERNAL_GETTEXT_SH_SCHEME is set (to fallthrough)
ok 2 - sanity: $GIT_INTERNAL_GETTEXT_TEST_FALLBACKS is set
ok 3 - sanity: $GIT_INTERNAL_GETTEXT_SH_SCHEME" is fallthrough
ok 4 - gettext: our gettext() fallback has pass-through semantics
not ok 5 - eval_gettext: our eval_gettext() fallback has pass-through semantics
not ok 6 - eval_gettext: our eval_gettext() fallback can interpolate variables
not ok 7 - eval_gettext: our eval_gettext() fallback can interpolate variables with spaces
not ok 8 - eval_gettext: our eval_gettext() fallback can interpolate variables with spaces and quotes
ok 1 - Testing Git::I18N with NO Perl gettext library
ok 2 - Git::I18N is located at /Users/cmcgee/git/git/t/../perl/build/lib/Git/I18N.pm
ok 3 - sanity: Git::I18N has 3 export(s)
ok 4 - sanity: Git::I18N exports everything by default
ok 5 - sanity: __ has a $ prototype
ok 6 - sanity: __n has a $$$ prototype
ok 7 - sanity: N__ has a $ prototype
ok 8 - Passing a string through __() in the C locale works
ok 9 - Get singular string through __n() in C locale
ok 10 - Get plural string through __n() in C locale
ok 11 - Passing a string through N__() in the C locale works
ok 12 # skip GETTEXT_LOCALE must be set by lib-gettext.sh for exhaustive Git::I18N tests
ok 13 # skip GETTEXT_LOCALE must be set by lib-gettext.sh for exhaustive Git::I18N tests
not ok 1 - git show a ISO-8859-1 commit under C locale
ok 2 # skip git show a ISO-8859-1 commit under a UTF-8 locale (missing GETTEXT_LOCALE)
ok 1 # skip gettext: Emitting UTF-8 from our UTF-8 *.mo files / Icelandic (missing GETTEXT_LOCALE)
ok 2 # skip gettext: Emitting UTF-8 from our UTF-8 *.mo files / Runes (missing GETTEXT_LOCALE)
ok 3 # skip gettext: Emitting ISO-8859-1 from our UTF-8 *.mo files / Icelandic (missing GETTEXT_ISO_LOCALE)
ok 4 # skip gettext: impossible ISO-8859-1 output (missing GETTEXT_ISO_LOCALE)
ok 5 # skip gettext: Fetching a UTF-8 msgid -> UTF-8 (missing GETTEXT_LOCALE)
ok 6 # skip gettext: Fetching a UTF-8 msgid -> ISO-8859-1 (missing GETTEXT_ISO_LOCALE)
ok 7 # skip gettext.c: git init UTF-8 -> UTF-8 (missing GETTEXT_LOCALE)
ok 8 # skip gettext.c: git init UTF-8 -> ISO-8859-1 (missing GETTEXT_ISO_LOCALE)
ok 1 # skip sanity: $GIT_INTERNAL_GETTEXT_SH_SCHEME" is poison (missing GETTEXT_POISON)
ok 2 # skip gettext: our gettext() fallback has poison semantics (missing GETTEXT_POISON)
ok 3 # skip eval_gettext: our eval_gettext() fallback has poison semantics (missing GETTEXT_POISON)
ok 1 - setup helper scripts
not ok 2 - credential_fill invokes helper
not ok 3 - credential_fill invokes multiple helpers
not ok 4 - credential_fill stops when we get a full response
not ok 5 - credential_fill continues through partial response
not ok 6 - credential_fill passes along metadata
not ok 7 - credential_approve calls all helpers
not ok 8 - do not bother storing password-less credential
not ok 9 - credential_reject calls all helpers
not ok 10 - usernames can be preserved
not ok 11 - usernames can be overridden
not ok 12 - do not bother completing already-full credential
not ok 13 - empty helper list falls back to internal getpass
not ok 14 - internal getpass does not ask for known username
not ok 15 - respect configured credentials
not ok 16 - match configured credential
not ok 17 - do not match configured credential
not ok 18 - pull username from config
not ok 19 - http paths can be part of context
ok 20 - helpers can abort the process
not ok 21 - empty helper spec resets helper list
not ok 1 - helper (cache) has no existing data
not ok 2 - helper (cache) stores password
not ok 3 - helper (cache) can retrieve password
not ok 4 - helper (cache) requires matching protocol
not ok 5 - helper (cache) requires matching host
not ok 6 - helper (cache) requires matching username
not ok 7 - helper (cache) requires matching path
not ok 8 - helper (cache) can forget host
not ok 9 - helper (cache) can store multiple users
not ok 10 - helper (cache) can forget user
not ok 11 - helper (cache) remembers other user
not ok 12 - helper (cache) can store empty username
not ok 13 - socket defaults to ~/.cache/git/credential/socket
not ok 14 - helper (cache) has no existing data
not ok 15 - helper (cache) stores password
not ok 16 - helper (cache) can retrieve password
not ok 17 - helper (cache) requires matching protocol
not ok 18 - helper (cache) requires matching host
not ok 19 - helper (cache) requires matching username
not ok 20 - helper (cache) requires matching path
not ok 21 - helper (cache) can forget host
not ok 22 - helper (cache) can store multiple users
not ok 23 - helper (cache) can forget user
not ok 24 - helper (cache) remembers other user
not ok 25 - helper (cache) can store empty username
not ok 26 - use custom XDG_CACHE_HOME if set and default sockets are not created
not ok 27 - credential-cache --socket option overrides default location
not ok 28 - use custom XDG_CACHE_HOME even if xdg socket exists
not ok 29 - use user socket if user directory exists
not ok 30 - use user socket if user directory is a symlink to a directory
not ok 31 - helper (cache --timeout=1) times out
not ok 1 - helper (store) has no existing data
not ok 2 - helper (store) stores password
not ok 3 - helper (store) can retrieve password
not ok 4 - helper (store) requires matching protocol
not ok 5 - helper (store) requires matching host
not ok 6 - helper (store) requires matching username
not ok 7 - helper (store) requires matching path
not ok 8 - helper (store) can forget host
not ok 9 - helper (store) can store multiple users
not ok 10 - helper (store) can forget user
not ok 11 - helper (store) remembers other user
not ok 12 - helper (store) can store empty username
not ok 13 - when xdg file does not exist, xdg file not created
ok 14 - setup xdg file
not ok 15 - helper (store) has no existing data
not ok 16 - helper (store) stores password
not ok 17 - helper (store) can retrieve password
not ok 18 - helper (store) requires matching protocol
not ok 19 - helper (store) requires matching host
not ok 20 - helper (store) requires matching username
not ok 21 - helper (store) requires matching path
not ok 22 - helper (store) can forget host
not ok 23 - helper (store) can store multiple users
not ok 24 - helper (store) can forget user
not ok 25 - helper (store) remembers other user
not ok 26 - helper (store) can store empty username
not ok 27 - when xdg file exists, home file not created
ok 28 - setup custom xdg file
not ok 29 - helper (store) has no existing data
not ok 30 - helper (store) stores password
not ok 31 - helper (store) can retrieve password
not ok 32 - helper (store) requires matching protocol
not ok 33 - helper (store) requires matching host
not ok 34 - helper (store) requires matching username
not ok 35 - helper (store) requires matching path
not ok 36 - helper (store) can forget host
not ok 37 - helper (store) can store multiple users
not ok 38 - helper (store) can forget user
not ok 39 - helper (store) remembers other user
not ok 40 - helper (store) can store empty username
not ok 41 - if custom xdg file exists, home and xdg files not created
not ok 42 - get: use home file if both home and xdg files have matches
not ok 43 - get: use xdg file if home file has no matches
not ok 44 - get: use xdg file if home file is unreadable
not ok 45 - store: if both xdg and home files exist, only store in home file
not ok 46 - erase: erase matching credentials from both xdg and home files
not ok 1 - extensions.partialclone without filter
not ok 2 - missing reflog object, but promised by a commit, passes fsck
not ok 3 - missing reflog object, but promised by a tag, passes fsck
not ok 4 - missing reflog object alone fails fsck, even with extension set
not ok 5 - missing ref object, but promised, passes fsck
not ok 6 - missing object, but promised, passes fsck
not ok 7 - missing CLI object, but promised, passes fsck
```
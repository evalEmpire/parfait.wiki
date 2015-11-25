## tl;dr

1. `./Configure -des -Dusethreads` (configure with threads)
2. `make` (build perl)
3. `make test` or `make minitest` (confirm everything works)
4. Make your change.
5. `make test` or `make minitest`

## Configure

Perl does not use the normal `configure` that other C programs use.  It uses `Configure` with completely different options.  Things like `--prefix` will not work.  A sparse list of options can be found in `INSTALL`.  The general configure command you want to run is...

    ./Configure -des -Dusethreads

`-des` will configure Perl with the defaults without prompting you.  `-Dusethreads` will configure Perl with threads; it's important to have them on while developing because code which works without threads might not work with them.

## Build

`make` works normally.

## Test

`make test` works normally.

Parallel testing can be used with `TEST_JOBS=N make test_harness`.  A good number is your number of cores + 1.

Individual tests can be run with `./perl -Ilib t/blah.t`.

## miniperl

Building all of Perl's standard libraries can take a while.  If you're working on core Perl functionality, you can build and test `miniperl`.  This can save a lot of time.

### Build

Instead of `make` run `make miniperl`.

### Test

Instead of `make test` run `make minitest`.
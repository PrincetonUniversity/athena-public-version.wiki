# Overview

Regression tests are comparisons of code output to accepted solutions. They are used to ensure that parts of the code that work are not broken in the course of development. There should ultimately be a suite of stringent tests utilizing different parts of the code. Modifications to the code should not be pushed to the repository if they break regression tests.

All regression testing is confined to `athena/test/regression/`; running these tests should have no effect outside this directory.

The regression tests for Athena++ are written in Python. They should be compatible with any Python 2.7 distribution. If they break in *later* versions of Python, please file a bug report and we can try to fix any incompatibilities.

# Usage

From the top-level `athena/` directory go to the regression test directory:
```ShellSession
cd test/regression
```
To run all test scripts that have been written, simply call
```ShellSession
python run_tests.py
```

Instead of running all tests, a single test can be run with
```ShellSession
python run_tests.py -s <test_name>
```
where the desired test is implemented in `scripts/tests/<test_name>.py`.

# Writing new tests

This section is written from the perspective of the `athena/test/regression/` directory.

## Test locations

In order to create a new regression test, start with a new file `<test_name>.py` in `scripts/tests/`. No other file need be modified; in particular, the test does not need to be enrolled anywhere. In fact, the top-level script that is called, `run_tests.py`, should *not* be modified.

A new test may very well need a new saved dataset to compare against. All such data files are kept in `data/`. New files, usually Athena++ outputs, can be added here if need be. Data files in this directory are considered part of the repository: new files should be committed, and other developers' files should not be tampered with. Please refrain from including excessively large and unwieldy files.

One may want to write common functions for use in other tests. These can be placed in `scripts/utils/` as detailed below.

## Definition of a test

The file `<test_name>.py` is a valid test if it defines a valid Python function `run_tests()` that takes no inputs and returns either `True` or `False` depending on whether the test passes or not.

There are no other requirements for a test to work, but of course tests should behave themselves and should not modify/delete anything that could affect the rest of the code.

See a preexisting file, such as `gr_shock_tube.py`, for a working example.

## Utilities

Because most regression tests will perform similar actions, a set of common utility functions is provided in `scripts/utils/`.

To use these functions in a script, one must import the appropriate file. For example, from the test implementation in `scripts/tests/<test_name>.py`, one can call the `make()` function in `scripts/utils/athena.py` by writing
```Python
import scripts.utils.athena as athena
athena.make()
```

### Athena++ interfacing

The file `scripts/utils/athena.py` defines Python routines for configuring, compiling, and running Athena++, as well as reading in certain output files. These functions are detailed here.

TODO: finish

### Comparisons between datasets

TODO: write
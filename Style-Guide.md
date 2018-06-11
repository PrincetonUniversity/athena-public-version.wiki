Conforming to a consistent style is crucial for code clarity.  A consistent style makes it easier for others to understand the implementation when reading the source code, and it may prevent bugs from being introduced into the codebase.

Style is very personal, and there is no one "correct" style for all codes.  However, in Athena++, all developers should make a best faith effort to conform to the following style guidelines.

### C++ files
The majority of the Athena++ source code consists of about 63,000 lines of C++ (*as of 6/11/18*). The most important guidelines to follow when editing or adding to this codebase:
* All code should conform to the C++11 standard, and it must compile with `g++`, `icc`, and `clang++` **without warnings** (sets of warning flags defined for each compiler in `tst/ci/set_warning_cflag.sh`). Avoid all language extensions.

* All code must be thoroughly commented. Use `//` (not `/* ... */`) for comments.  All `.cpp` files must begin with license boilerplate (as found in, e.g., `main.cpp`). <!-- Final implementation should include [doxygen](http://www.stack.nl/~dimitri/doxygen/index.html) annotation of classes and functions. -->

* Indent by 2 space characters, maximum line length of 90 characters, do not use tabs for indenting.

* Strongly avoid use of cpp macros to define inline functions.  Avoid use of `#ifdef...#endif` blocks if at all possible.

* Use header (`.hpp`) files to define classes and function prototypes.  Function implementation should be in corresponding source code (`.cpp`) file.  Exceptions may be necessary (e.g. `athena_array.hpp`).

* File names: all lower case, words separated by underscore, e.g. `parameter_input.cpp`

* Type names (classes, structs, typedefs, enums, ...): capitalize each word and avoid use of underscores, e.g. `InputParameters`

* Function names: treat like type names; use capitals for each word and avoid underscores, e.g. `MyFunction`.

* Variable names: all lower case, words separated by underscore, e.g. `iso_csound`

* Performance and clarity are the top priorities, with performance being the most important. No feature of C++ shall be used that sacrifices performance compared to an implementation in C. If clarity must be sacrificed for performance, the corresponding code segments must be thoroughly commented.

* No reliance on external libraries (not even Boost, Blitz++, or I/O libraries), except when
absolutely necessary (e.g. OpenMP, MPI, FFTW, HDF5).

*Athena++ API-specific recommendations:*
* Use `il, iu, jl, ju, kl, ku` for local limits for loops along the x1, x2, x3 indices, respectively, to avoid confusion with the `is, ie, js, je, ks, ke` members of the `MeshBlock` class. The latter refer to the indices of the lower and upper boundaries of the real (non-ghost) zones in each direction. The former may extend into the ghost zones depending on the particular computation or stencil.

For topics not specified in this guide, follow the recommendations of the [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html). In addition to the above guidelines, the following error codes from the Google C++ Style Guide are some of rules that are enforced when committing changes to Athena++ with the [[Continuous Integration (CI)]] infrastructure:
- Do not use namespace using-directives.  Use using-declarations instead.  `[build/namespaces] [5]`
- You don't need a `;` after a `}`  `[readability/braces]` `[4]`
- If an else has a brace on one side, it should have it on both  `[readability/braces] [5]`
- `{` should almost always be at the end of the previous line  `[whitespace/braces] [4]`
- Missing space before else  `[whitespace/braces] [5]`
- No trailing whitespace
- Header order and alphabetize header includes
  - Exclude OpenMP, MPI, FFTW headers
- Header guard style
- Add `#include <string>` for string  `[build/include_what_you_use] [4]`
- Don't use if/else if without an else clause if it initializes a variable (fall-through)
- Use space before and after inline comment starting characters ` // `

Paraphrasing Google's guide,
> The benefit of a style rule must be large enough to justify asking everyone to remember it.

In that spirit, the following are some of the Google C++ Style Guide rules that are explicitly **suppressed/ignored**:
- `[whitespace/commas]`
- `[whitespace/operators]` (although you should use whitespace between operators!)

For the most up to date C++ style rules for Athena++, refer to the `CPPLINT.cfg` file in the root project directory.

#### Checking C++ style
The [[Continuous Integration (CI)]] setup automatically checks changes to `master` to ensure that the style of C++ files remain consistent.

It uses `cpplint.py`, a script developed by Google to identify

```
// nolint
```

A copy of this script is stored in the Athena++ repository in the `tst/style/` directory for convenience. The `cpplint_athena.sh` also stored in that directory automatically pipes the appropriate C++ files in `src/` to both `cpplint.py` and additional style checks created specifically for Athena++.

Users

### Python utilities
Although Athena++ is primarily a C++ code, Python files serve several important auxiliary functions in the project:
* [[Configuring]] the solver with `./configure.py` in the root directory
* [[Regression Testing]] with scripts in the `tst/regression/` folder
* [[Reading Data Into Python]] and visualizing with scripts in the `vis/` folder

The ~7,000 lines of Python code in the project (*as of 6/11/18*) therefore merit a set of policies to ensure their maintainability. When modifying the `.py` files in the above locations or adding new Python to the repository, follow [PEP 8 (Style Guide for Python Code)](https://www.python.org/dev/peps/pep-0008/) and [PEP 257 (Docstring Conventions)](https://www.python.org/dev/peps/pep-0257/) guidelines. Some of the most important rules, taken directly from PEP and [pycodestyle Error Codes](http://pycodestyle.pycqa.org/en/latest/intro.html#error-codes), to follow are: (commentary/reasoning in italics and Athena++ modifications to the rules in bold)
* Use 4 spaces per indentation level. Use spaces, not tabs. `[E101, E111]`
  * *The 4 space indent accentuates nested blocks, which can prevent nasty bugs in a whitespace-sensitive language like Python.*
* The Python standard library is conservative and requires limiting lines to 79 characters (and docstrings/comments to 72). [...] it is okay to increase the nominal line length from 80 to 100 characters `[E501]`
  * **Athena++ change**: Relaxed to 90 characters to be consistent with above C++ style
* Function names should be lowercase, with words separated by underscores as necessary to improve readability.
* Whitespace:
  * Always surround these binary operators with a single space on either side: assignment (=), augmented assignment (+=, -= etc.), comparisons (==, <, >, !=, <>, <=, >=, in, not in, is, is not), Booleans (and, or, not). The exception to that is when `=` is used to set named parameters. `[E225]`
  * **Athena++ change**: "Use whitespace around arithmetic operator" `[E226]` is disabled so that condensed array indexing such as `rho[nx3+2, 1, 0]` can be used.
  * Use whitespace after ‘,’ , ‘;’, or ‘:’ `[E231]`
* Blank lines:
  * Surround top-level function and class definitions with two blank lines. `[E302]`
  * Method definitions inside a class are surrounded by a single blank line. `[E301]`
* The preferred way of wrapping long lines is by using Python's implied line continuation inside parentheses, brackets and braces. Long lines can be broken over multiple lines by wrapping expressions in parentheses. These should be used in preference to using a backslash for line continuation. `[E122, E124, E127, E128]`
  * *There is a potential danger when using `\` for line continuation when there are stray trailing whitespace characters. Using `(...)` to wrap an expression over multiple lines is more expressive.*
* Continuation lines should align wrapped elements either vertically using Python's implicit line joining inside parentheses, brackets and braces, or using a hanging indent. When using a hanging indent the following should be considered; there should be no arguments on the first line and further indentation should be used to clearly distinguish itself as a continuation line. `[E125, E131, E133]`
  * *The use of hanging indents is encouraged. `[E121, E126]` error codes are suppressed, so any amount of additional indentation (not just 4 spaces) is allowed as long as it is distinguishable from required indentation (such as from an `if` statement). For example:*
```python
# Set cell center functions for preset coordinates
if center_func_1 is None:
    if (coord == 'cartesian' or coord == 'minkowski' or coord == 'tilted'
           or coord == 'sinusoidal' or coord == 'kerr-schild'):
        def center_func_1(xm, xp): return 0.5 * (xm + xp)
```

<!-- The PEP 8 guide provides a mix of clear-cut rules and recommendations; the ambiguity of choice may be confusing for some users. This also explains why certain pycodestyle error codes are DEFAULT_IGNORE -->

For the most up to date Python style rules for Athena++, refer to the `setup.cfg` file in the root project directory.

#### Checking Python style
<!-- mention/consider alternatives such as PyLint? -->
The [`flake8`](http://flake8.pycqa.org/en/latest/) Python module is the tool used for checking Python style in Athena++. This popular command line utility wraps the PyFlakes, `pycodestyle` (formerly `pep8`), and [McCabe](https://github.com/PyCQA/mccabe) (for checking code complexity) tools. It can be installed from `pip` and run directly from the root Athena++ directory without any options.  If `flake8` was installed to a directory in the shell's search `PATH`, it can be executed via:
```
flake8
```
Or, the module can be invoked as a script from the specific version of Python it was installed for:
```
python2.7 -m flake8 ...
```
The tool will check every `*.py` file in the subdirectories and output the line numbers, error codes, and description for every violation of a style rule. Analogous to `CPPLINT.cfg` for the C++ style checker `cpplint.py`, the `flake8` linter refers to a Project [Configuration](http://flake8.pycqa.org/en/latest/user/configuration.html) file, `setup.cfg`, in the root Athena++ directory. This version-controlled file stores the suppressed error codes and other linter options under the `[flake8]` section.
<!--  Note, Google's `cpplint.py` stored in `tst/style/` should be excluded from the linting process. -->

In a similar fashion as the C++ style linter, the [[Continuous Integration (CI)]] servers will execute `flake8` before running any regression tests and will report the build as failed whenever Python style conventions are broken. Athena++ developers should use this tool locally when modifying or adding Python source code; if the `flake8` output is not empty, correct any style errors before pushing your local changes.

The following comment ("no quality assurance") can be added to the end of any line to disable [a subset of `pycodestyle` error codes](http://pycodestyle.pycqa.org/en/latest/intro.html#error-codes) for that line (such as maximum line length):
```python
# noqa
```
Its use should be reserved for special cases, such as long strings whose formatting must not be modified (like the XDMF headers) or where dividing the strings might greatly diminish readability.

[`autopep8`](https://github.com/hhatto/autopep8) can be used on the command line to automatically fix most style inconsistencies. The tool can be installed from `pip`, and it uses the local project configuration defined in `setup.cfg`'s `[flake8]` section to decide which style conventions to apply, by default. To modify all the `*.py` files in-place from the root project directory, use:
```
autopep8 --in-place --recursive --aggressive --aggressive --global-config=./setup.cfg .
```
(The use of `--global-config` is redundant here). The converted files may need to be manually edited to fix any style violations that `autopep8` was unable to automatically correct.

### Miscellaneous files
The Athena++ repository also includes Bash scripts, `athinput.` input files, Markdown documentation, YAML configurations, and other miscellaneous file formats. No specific style guidelines are enforced for these files, but it is recommended that users consult the style of existing examples of these formats in the repository when working with them.

 <!-- TODO: add Git hooks for checking style -->

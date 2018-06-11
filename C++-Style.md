### General C++ style guidelines
The majority of the Athena++ source code consists of about 63,000 lines of C++ (*as of 6/11/18*). The most important guidelines to follow when editing or adding to this codebase:
* All code should conform to the C++11 standard, and it must compile with `g++`, `icc`, and `clang++` **without warnings** (sets of warning flags defined for each compiler in `tst/ci/set_warning_cflag.sh`). Avoid all language extensions.

* All code must be thoroughly commented. Use `//` (not `/* ... */`) for comments.  All `.cpp` files must begin with license boilerplate (as found in, e.g., `main.cpp`). <!-- Final implementation should include [doxygen](http://www.stack.nl/~dimitri/doxygen/index.html) annotation of classes and functions. -->

* Indent by 2 space characters, limit maximum line length to 90 characters, and do not use tabs for indenting.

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

### Google C++ Style Guide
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

### Checking C++ style
The [[Continuous Integration (CI)]] setup automatically checks changes to `master` to ensure that the style of C++ files remains consistent. Before executing the [[Regression Testing]] to ensure correctness of the solver, the testing pipeline uses [`cpplint.py`](https://github.com/google/styleguide/tree/gh-pages/cpplint), a script developed by Google to identify style errors. A copy of this script is stored in the Athena++ repository's `tst/style/` directory for convenience.

While `cpplint.py` accepts a variety of option flags at the command line, it also automatically searches the current, parent, and child directories for files named `CPPLINT.cfg` which can contain configurations for the style linter. One such file is version controlled in the Athena++ root directory and is primarily used to encode the filters for suppressing/ignoring style rules; any `CPPLINT.cfg` in subdirectories will override these project settings for the nested folder's contents.  

A similar setup is used to check [[Python Style]] in the CI framework.

The `cpplint_athena.sh` Bash script, also stored in the `tst/style/` directory, automatically pipes the appropriate C++ files in `src/` to both `cpplint.py` and additional style checks created specifically for Athena++ source code management, including:
* All `std::sqrt()` and `std::cbrt()` function calls reside in the `std::`, not global, namespace
* No tab characters are used

Users


```
// NOLINT
```

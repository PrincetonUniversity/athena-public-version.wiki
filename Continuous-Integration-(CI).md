[Continuous integration](https://en.wikipedia.org/wiki/Continuous_integration) (CI) is the software development practice of frequently integrating small code changes into a central repository. CI best practices often include automating the building, testing, and deploying of the application. Apart from avoiding the "integration hell" and merge conflicts that can occur when infrequently adding large sets of changes, adopting CI offers several advantages:
- Bugs are detected quickly and fixed easily after they are introduced -> improving developer collaboration
- Lower testing costs -> saving developer time and effort performing manual testing
- Increased confidence in the stability and robustness of changes -> allowing developers to focus on writing higher quality code

Continuous integration may include many policies and tools, including the basic use of a version control system (VCS) / source control management (SCM) setup such as Git. Above all, it is a [cultural commitment from the developers](https://www.atlassian.com/continuous-delivery/how-to-get-to-continuous-integration) to commit changes frequently, fix broken code immediately, and write and maintain tests that cover all aspects of the project. See [Agile Alliance: Continuous Integration](https://www.agilealliance.org/glossary/continuous-integration) and [Travis CI: What is CI?][1] for more info.

Hereafter in this Wiki page, continuous integration will refer to the platforms and tools used for the **automated building and testing** of Athena++, also known as CI servers or build servers. While the initial setup and maintenance overhead of the build environment and automated testing suite are non-trivial, the costs are justified for collaborative software development on a project as large as Athena++.

### Setup summary
Continuous integration for the Athena++ private GitHub repository is currently provided by Travis CI and a Jenkins server. Both services independently check:
- All tests in the [[Regression Testing]] framework to check code functionality
- Code <a href="https://en.wikipedia.org/wiki/Lint_(software)">linters</a> to ensure that conventions in the [[Style Guide]] are obeyed

In order to test as many potential user environments as possible, these test are repeated using a mix of compilers and library versions. All CI-specific files are located in `tst/ci/` folder and the `.travis.yml` hidden file in the root directory. All CI files are automatically excluded from the public version of the code when releases are created using the scripts in `pub/` directory (also excluded from public releases).

Builds are triggered on both platforms whenever:
1. A pull request targeting the `master` branch is opened or updated with new commits
2. Commits are pushed to `master`
3. A user manually triggers builds directly on the platforms (or by [comment commands](https://github.com/jenkinsci/ghprb-plugin/blob/master/README.md) in the Jenkins Pull Request builder)
<!-- the new GitHub Checks API also enables manually restarting builds for Travis CI on GitHub -->

Jenkins and Travis CI build statuses are reported through several channels:
* Pending, passing, or failing status is directly to the repository via the [GitHub status checks](https://help.github.com/articles/about-status-checks/) and the new Checks API tab (Travis CI builds of pull requests only)
* Finished test results are posted to the Slack workspace's `#development` channel
* Build failures (with attached logs) are emailed to certain CI server/repository administrators.

All of these settings are configurable.

#### Summary and comparison of build environments
The below table summarizes the rough division of build environments between the Travis CI and Jenkins services.

*Last updated on 6/8/2018.*

|                  |                  | Travis CI        | Jenkins          |
|------------------|------------------|------------------|------------------|
| **Hardware**     | Infrastructure   |  Docker container on Amazon EC2 (Linux) <br> VM image on Google GCE (macOS)| Compute node on PICSciE Perseus cluster |
|                  | CPU              | Unspecified x86_64             |  Intel Xeon CPU E5-2680 v4 @ 2.40GHz             |
|                  | Cores            | 2                | Dual-socket, 14 each |
|                  | Memory           |     4 GB         | 128 GB |
| **Operating systems** | Linux | Ubuntu 14.04 "Trusty" | Red Hat Enterprise Linux (RHEL) 7 |
|        | macOS | Xcode 9.3 macOS 10.13.2 High Sierra (MPICH) <br> Xcode 8.3 macOS 10.12 Sierra (OpenMPI) | - |
|        | Windows | -         | -
| **C++ compilers**| Intel `icc`     | - | 18.0.2 |
|                  | GNU `g++` | 4.8.4 (Ubuntu) | 6.3.1 |
|                  | `clang++` |  5.0.0 (Ubuntu) <br> Apple clang-902.0.39.1 (macOS) <br> Apple clang-802.0.38 (macOS) | - |
| **MPI libraries**    | Intel MPI | - | 2018 Release 2 (with `icc`) |
|                  | OpenMPI   | 3.0.2 | 1.10.2 (with `g++`)|
|                  | MPICH     | 3.2.1 | - |
| **Other libraries**  | Python  | 3.4.3 (Ubuntu) <br> 3.6 (macOS) | 2.7 |
|                  | FFTW | 3.3.7 | 3.3.4 |
|                  | HDF5 | 1.10.1  | 1.8.12 |
<!-- Maybe split the Travis CI column into 2x cols: Ubuntu Docker vs. macOS VM -->
<!-- Use "h5fc -showconfig" to get HDF5 library version on Perseus (not explicitly loading any HDF5 modules right now) -->

- OpenMPI [changed their version numbering scheme](https://www.open-mpi.org/papers/versioning-update-2015/) in 2015 to something similar to Semantic Versioning (as Athena++ uses). OpenMPI 1.10.2 was released 1/21/2016, OpenMPI 2.1.1 was released 5/10/2017, and OpenMPI 3.0.2 was released 6/1/2018. See [OpenMPI Release Timeline](https://www.open-mpi.org/software/ompi/versions/timeline.php).
- FFTW and HDF5 libraries are built from the GNU Complier Collection (GCC) for all services and build jobs.
- After the first build, Travis CI caches the compiled libraries in order to reduce the startup time of the jobs. The cache can be manually deleted at any time.
  - Installed with Homebrew for macOS builds
  - Installed from source with GCC for Ubuntu builds
- Jenkins uses the [Environment Modules](http://modules.sourceforge.net/) package installed on the Linux clusters to load the requisite build environment libraries.
- Different Python libraries are used primarily to ensure that the [[Regression Testing]] scripts remain compatible with both Python 3 and 2, especially regarding `print()` function usage, string/byte encoding, and list vs. iterator behavior.

The Travis CI [Build Matrix](https://docs.travis-ci.com/user/customizing-the-build#Build-Matrix) tests both MPICH and OpenMPI with both `g++` and `clang++` on Ubuntu containers. When combined with the 2x (MPICH, OpenMPI) + Apple `clang++` jobs, Travis CI executes a total of 6 independent jobs for each build.

### Using CI infrastructure

#### Viewing build statuses and detailed build logs
For most Athena++ development, the user does not need to be concerned about the details of the continuous integration setup; the automated tools run silently in the background and will report one of the following status check symbols next to the commit, pull request, or branch:
- **Pending**: yellow circle
- **Passed**: green checkmark
- **Failed**: red x

Clicking the status check symbol will list the individual status check symbols for both Jenkins and Travis CI along with links to the build logs on the CI servers, e.g.:

![Athena++ GitHub status checks example](./images/github_status_checks_master.png)

The detailed build logs provide the console output of the automated test suite and should be consulted when a build is marked as failed in order to debug the code. In addition, the `README.md` in the project's root directory contains GitHub badges displayed on the main page of the repository. The clickable badges show the current states of the `master` branch builds on both platforms.
<!-- github.com is whitelisted for the Jenkins server, so this Badge status is automatically updated without being behind the Princeton firewall -->

Unlike Travis CI, the Jenkins server at PISciE requires a Jenkins account based on a [Princeton netID](http://www.princeton.edu/oit/students/getting-connected/), so you won't be able to view the build logs without one. Furthermore, access to the server is only available for connections behind the Princeton firewall and authenticated through the Central Authentication Service (CAS). Contact [David Luet](mailto:luet@Princeton.EDU) to request access to the Jenkins server and Read access for the Athena projects for your Princeton netID, especially if you work with vectorization or if your code often runs into problems with the Intel compiler. Princeton Research Computing also offers a [Jenkins Tutorial](http://jenkins-doc.princeton.edu/tutorial.html) and maintains a computing blog with [additional Jenkins information](https://oncomputingwell.princeton.edu/2018/01/triggering-a-jenkins-build-every-time-changes-are-pushed-to-a-git-branch-on-github/).

#### Building pull requests
In addition to checking that any changes to `master` pass the tests, the CI servers can also be useful tools for iterative development of pull requests. Users are encouraged to open pull requests targeting the upstream `master` branch as soon as possible, even for incomplete feature branches. This will prompt Jenkins and Travis CI to immediately build a merged version of the pull request. Whenever new commits are added to the pull request's source branch, a new build is queued.

See subsections on building pull requests in the [[Jenkins]] and [[Travis CI]] Wiki pages for details specific to each platform. 

#### Tips and tricks
- `[ci skip]` or `[skip ci]` can be added anywhere to a commit message to [skip the Travis CI build](https://docs.travis-ci.com/user/customizing-the-build/#Skipping-a-build) for that commit.
  - `[skip ci]` will also prevent Jenkins jobs, by default. This keyword can be modified.

Travis CI and Jenkins testing can easily be extended from `master` to other branches by editing `.travis.yml` and jenkins.princeton.edu project configuration, respectively.

### Maintaining CI infrastructure
When the [[Regression Testing]] files in `tst/regression/` change, the `tst/ci/travis/run_tests_travis.sh` and `tst/ci/jenkins/run_jenkins_perseus.sh` scripts may need to be manually updated in order to run the new tests correctly.

The `pgen_compile.py` regression test compiles each of the [[Problem Generators]] with a variety of solver configurations. The Bash script `tst/ci/set_warning_cflag.sh` is used to define compiler-dependent sets of warning flags to check for strict compliance in this regression test. If a new compiler version is added to the CI setups, this script may require modification.

The [code coverage](https://en.wikipedia.org/wiki/Code_coverage) of the regression tests should be periodically analyzed using services such as Codecov, Code Climate, etc.

<!--
**To add and document**:
- [ ] Code coverage analysis with Codecov, Code Climate, etc.
- [ ] Static program analysis with Coverity, etc.
- [ ] PEP8 Python Style checker
- [ ] Checks API extension to Jenkins and annotations for build steps with Travis CI
- [ ] Short vs. long test sets via `cron`
-->

[1]: https://docs.travis-ci.com/user/for-beginners/#What-is-Continuous-Integration-(CI)%3F

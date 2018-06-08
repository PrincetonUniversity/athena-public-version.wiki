[Continuous integration](https://en.wikipedia.org/wiki/Continuous_integration) (CI) is the software development practice of frequently integrating small code changes into a central repository. CI best practices often include the automated building, testing, and deploying the application. Apart from avoiding the "integration hell" and merge conflicts that can occur when infrequently merging large sets of changes, adopting CI offers several advantages:
- Bugs are caught more quickly after introduction; reduced friction among developers when collaborating
- Lower testing costs; saved developer effort in manual testing
- Increased confidence in the stability and robustness of changes leads to higher quality code

Continuous integration may include many policies and tools, including the basic use of a version control system (VCS) / source control management (SCM) setup such as Git. Above all, it is a [cultural commitment from the developers](https://www.atlassian.com/continuous-delivery/how-to-get-to-continuous-integration) to commit changes frequently, fix broken code immediately, and write and maintain tests that cover all aspects of Athena++. See [Agile Alliance: Continuous Integration](https://www.agilealliance.org/glossary/continuous-integration) and [Travis CI: What is CI?](https://docs.travis-ci.com/user/for-beginners/#What-is-Continuous-Integration-(CI) for more info.

Hereafter in this Wiki page, continuous integration will refer to the platforms and tools used for the **automated testing** of Athena++, also known as CI servers or build servers. While the initial setup and maintenance overhead of the build environment and automated testing suite are non-trivial, the benefits for a large software project such as Athena++ merit the costs.

### Setup summary
Continuous integration for the Athena++ private GitHub repository is currently provided by Travis CI and a Jenkins server. Both services independently check:
- All tests in the [[Regression Testing]] framework to check code functionality
- Code <a href="https://en.wikipedia.org/wiki/Lint_(software)">linters</a> to ensure that conventions in the [[Style Guide]] are obeyed

In order to test as many potential user environments as possible, these test are repeated using a mix of compilers and library versions. All CI-specific files are located in `tst/ci/` folder and the `.travis.yml` hidden file in the root directory. All CI files are excluded from the public version of the code.

Builds are triggered on both platforms whenever:
1. A pull request targeting the `master` branch is opened or updated with new commits
2. Commits are pushed to `master`
3. Manually triggered on the platforms (or by [comment commands](https://github.com/jenkinsci/ghprb-plugin/blob/master/README.md) in the Jenkins Pull Request builder)

Jenkins and Travis CI build statuses are reported through several channels:
* Pending, passing, or failing status is directly to the repository via the [GitHub status checks](https://help.github.com/articles/about-status-checks/) and the new Checks API tab (Travis CI builds of pull requests only)
* Finished test results are posted to the Slack workspace's `#development` channel
* Build failures (with attached logs) are emailed to certain CI server/repository administrators.

All of these settings are configuragble.

#### Travis CI

[Travis CI](https://travis-ci.com/) is a cloud-based, hosted
["Software as a Service" (SaaS)](https://en.wikipedia.org/wiki/Software_as_a_service) that provides continuous integration for projects hosted on GitHub. Travis CI offers free builds for open source projects in public repositories; the Athena++ private development repository for receives two free concurrent builds under their Education program.
<!-- The API and core is open-source; Travis CI used to fully open-source but turned into a company in 2012 -->

[Customizing the Build](https://docs.travis-ci.com/user/customizing-the-build) is defined completely in the hidden file `.travis.yml` in the root directory of the repository. The file is written in [YAML](https://en.wikipedia.org/wiki/YAML), a data serialization language (similar to JSON) that is commonly used for configuration files. This file  Additional helper scripts for installing library dependencies FFTW, MPICH, and OpenMPI are located in `tst/ci/travis`. All files are version controlled with Athena++ so that the build configuration details are never lost and can safely evolve with the source code.

From [Travis CI: Who has access to the builds?](https://docs.travis-ci.com/user/travis-ci-for-private/#Who-has-access-to-the-builds%3F), any user who has access to the private Athena++ repository can view the Travis CI builds:
> Access rights on Travis CI is based on the access rights on GitHub:
 - Users that can access a repository on GitHub can see the build status and logs on Travis CI.
 - Users that can push to a repository on GitHub can trigger, cancel and restart builds, and change its settings.
 - Users that have admin access to a repository on GitHub can enable/disable it on Travis CI.

As of 5/18/2018, the Travis CI GitHub App has replaced the deprecated Travis CI GitHub Service in the private Athena++ repository. The new interface supports the [GitHub Checks API](https://blog.github.com/2018-05-07-introducing-checks-api/), so users can see the test results for commits and Pull Requests directly on GitHub in a way that should make the testing stages very clear, for example as seen [here](https://github.com/PrincetonUniversity/athena/runs/991733). Future customization will improve the annotations of failed builds, e.g. it will show if the tests failed during the C++ style check for line length <=90 or during the compilation of a particular file in `pgen/`.

#### Jenkins
[Jenkins](https://en.wikipedia.org/wiki/Jenkins_%28software%29) is an open source automation server written in Java. Plugins are used to manage functionalities and interfaces with a variety of VCS and other tools. Princeton University's Research Computing (RC) department operates a Jenkins server on campus that is shared by computational projects and users.

The Jenkins setup is configured as two Projects in the `athena/` folder:
- `PrincetonUniversity_athena_jenkins_commit` automatically tracks, builds, and tests pushes to `master` branch on PrincetonUniversity/athena
- `PrincetonUniversity_athena_jenkins_commit`

Both project configurations at https://jenkins.princeton.edu/ are version controlled via  a Git repository that the Jenkins server administrator controls. The Jenkins server merely orchestrates the automation of the build and testing cycle; the actual build jobs run on slave nodes that can be configured on most of the PICSciE clusters.

Currently, Jenkins is configured to use the Perseus cluster as the exclusive build environment for Athena++; the following command is executed through the [Slurm Workload Manager](https://en.wikipedia.org/wiki/Slurm_Workload_Manager):
```bash
#!/usr/bin/env bash
export BASH_ENV=$HOME/.bashenv
salloc -N1 -n4 --time=3:50:00 ./tst/ci/jenkins/run_jenkins_perseus.sh
```

#### Summary and comparison of build environments


Ensures that the Regression Test scripts are compatible with both Python 3 and 2, e.g. with `print()` usage and string-I/O.

The below table summarizes a rough division of build environment and test configuration types between the Travis CI and Jenkins services.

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
<!-- Use "h5fc -showconfig" to get HDF5 library version on Perseus (not explictly loading any HDF5 modules right now) -->

- OpenMPI [changed their version numbering scheme](https://www.open-mpi.org/papers/versioning-update-2015/) in 2015. OpenMPI 1.10.2 was released 1/21/2016, and OpenMPI 2.1.1 was released 5/10/2017. See [OpenMPI Release Timeline](https://www.open-mpi.org/software/ompi/versions/timeline.php).
- FFTW and HDF5 libraries are built from the GNU Complier Collection (GCC) for all services and build jobs.
- After the first build, Travis CI caches the compiled libraries in order to reduce the startup time of the jobs. The cache can be manually deleted at any time.
  - Installed with Homebrew for macOS builds
  - Installed from source with GCC for Ubuntu builds
- Jenkins uses the [Environment Modules](http://modules.sourceforge.net/) package installed on the Linux clusters to load the requisite build environment libraries.

The Travis CI [Build Matrix](https://docs.travis-ci.com/user/customizing-the-build#Build-Matrix) tests both MPICH and OpenMPI with both `g++` and `clang++` on Ubuntu containers. When combined with the 2x (MPICH, OpenMPI) + Apple `clang++` jobs, Travis CI executes a total of 6 independent jobs for each build.

### Using CI infrastructure
For most development, the user does not need to be concerned about the details of the continuous integration setup--- the automated tools will run silently in the background and will inform the user if the changes fail any of the tests. However, the CI servers can be useful tools for iterative development of pull requests. 

Clicking the status green checkmark or red x next to your commit or pull request should let you know if you broke anything

Unlike Travis CI, the Jenkins server at PISciE requires an account based on a [Princeton netID](http://www.princeton.edu/oit/students/getting-connected/), so you wont be able to view the build logs without one (and being behind the Princeton firewall).

Contact [David Luet](mailto:luet@Princeton.EDU) to request Jenkins access for your Princeton netID, especially if you work with vectorization or your code often runs into problems with the Intel compiler. Princeton Research Computing also offers a [Jenkins Tutorial](http://jenkins-doc.princeton.edu/tutorial.html) and has a computing blog with [additional Jenkins information](https://oncomputingwell.princeton.edu/2018/01/triggering-a-jenkins-build-every-time-changes-are-pushed-to-a-git-branch-on-github/).

### Maintaining CI infrastructure

When the [[Regression Testing]] files in `tst/regression/` change, the `.travis.yml` and `tst/ci/jenkins/run_jenkins_perseus.sh` may need to be manually updated to run the new tests correctly.

The `pgen_compile.py` regression test compiles each of the [[Problem Generators]] with a variety of solver configurations. The Bash script `tst/ci/set_warning_cflag.sh` is used to define compiler-dependent sets of warning flags to check for strict compliance in this regression test.


increase the [code coverage](https://en.wikipedia.org/wiki/Code_coverage)


<!--
**To add and document**:
- [ ] Code coverage analysis with Codecov, Code Climate, etc.
- [ ] Static program analysis with Coverity, etc.
- [ ] PEP8 Python Style checker
- [ ] Checks API extension to Jenkins and annotations for build steps with Travis CI
- [ ] Short vs. long test sets via `cron`
-->

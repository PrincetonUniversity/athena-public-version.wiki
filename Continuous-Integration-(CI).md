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

#### Travis CI

[Travis CI](https://travis-ci.com/) is a cloud-based, hosted
["Software as a Service" (SaaS)](https://en.wikipedia.org/wiki/Software_as_a_service) that provides continuous integration for projects hosted on GitHub. Travis CI offers free builds for open source projects in public repositories; the Athena++ private development repository receives two free concurrent builds under their Education program. Each job in a build is currently limited to 120 minutes under this plan
<!-- The API and core is open-source; Travis CI used to fully open-source but turned into a company in 2012 -->
<!-- TODO: add instructions about 30 min interactive debug sessions? -->

[Customizing the Build](https://docs.travis-ci.com/user/customizing-the-build) is defined completely in the hidden file `.travis.yml` in the root directory of the repository. The file is written in [YAML](https://en.wikipedia.org/wiki/YAML), a data serialization language (similar to JSON) that is commonly used for configuration files. This file is largely used to define the [phases and jobs](https://docs.travis-ci.com/user/for-beginners/#Builds%2C-Jobs%2C-Stages-and-Phases) in the build lifecycle from `install`-ing dependencies, to calling the test `script`, to defining the follow-up actions for `after_success` and `after_failure`.
<!-- TODO: add Build Stages (Beta): https://docs.travis-ci.com/user/build-stages/ -->

The actual regression tests are called during the `script` phase in `tst/ci/travis/run_tests_travis.sh`, a Bash script executed with `set -e` so that the script exits immediately after the first error. Additional helper scripts for installing library dependencies FFTW, MPICH, and OpenMPI are located in `tst/ci/travis/`. All Travis CI files are version controlled with Athena++ so that the build configuration details are never lost and can safely evolve with the source code.

Any user who has access to the private Athena++ repository can view the Travis CI builds directly on https://travis-ci.com. From [Travis CI: Who has access to the builds?](https://docs.travis-ci.com/user/travis-ci-for-private/#Who-has-access-to-the-builds%3F):
> Access rights on Travis CI is based on the access rights on GitHub:
 - Users that can access a repository on GitHub can see the build status and logs on Travis CI.
 - Users that can push to a repository on GitHub can trigger, cancel and restart builds, and change its settings.
 - Users that have admin access to a repository on GitHub can enable/disable it on Travis CI.

As of 5/18/2018, the Travis CI GitHub App has replaced the deprecated GitHub Service + Webhook setup in the private Athena++ repository. The new interface supports the [GitHub Checks API](https://blog.github.com/2018-05-07-introducing-checks-api/), so the build environment, test stages, and build results for pull requests are summarized directly on GitHub. <!-- will this be extended to commits? -->
An example for Athena++ can be seen [here](https://github.com/PrincetonUniversity/athena/runs/991733). Future customization will improve the annotations of failed builds. For example, it might provide a one line summary if the tests failed during the C++ style check for maximum line length <=90 versus during the compilation of a particular file in `pgen/`.

#### Jenkins
[Jenkins](https://en.wikipedia.org/wiki/Jenkins_%28software%29) is an open source automation server written in Java. Plugins are used to manage functionalities and interfaces with a variety of VCS and other tools. Princeton University's Research Computing (RC) department operates a Jenkins server as a shared resource for computational projects and users on campus.

The Jenkins setup for Athena++ is configured as two Projects in the `athena/` [Folder](https://www.cloudbees.com/products/cloudbees-jenkins-platform/team-edition/features/folders-plugin):
- `PrincetonUniversity_athena_jenkins_commit` automatically tracks, builds, and tests any commits pushed to the `master` branch on PrincetonUniversity/athena
- `PrincetonUniversity_athena_jenkins_PR` automatically builds any pull requests targeting `master` opened by whitelisted authors on PrincetonUniversity/athena

As of June 2018, there is no GitHub App for Jenkins integration; the server primarily interacts with GitHub via [Webhooks](https://help.github.com/articles/about-webhooks/) that deliver messages triggered by certain activities on the repository. They are configured by Athena++ repository administrators under [Settings > Webhooks](https://github.com/PrincetonUniversity/athena/settings/hooks).

Both project configurations at https://jenkins.princeton.edu/ are version controlled via  a Git repository that the Jenkins server administrator (David Luet) controls. The Jenkins server merely orchestrates the automation of the build and testing cycle; the actual build jobs run on slave nodes that can be configured on most of the PICSciE clusters.
The build consists of executing the following command through the [Slurm Workload Manager](https://en.wikipedia.org/wiki/Slurm_Workload_Manager) on the worker computer:
```bash
#!/usr/bin/env bash
export BASH_ENV=$HOME/.bashenv
salloc -N1 -n4 --time=3:50:00 ./tst/ci/jenkins/run_jenkins_perseus.sh
```

Currently, Jenkins is configured to use the Perseus cluster as the exclusive build environment for Athena++; four independent Build Executors are allocated to the projects under `perseus_kfelker`, but they are subject to the same queuing on Persues as normal Slurm jobs. The Build Executor utilization of the two projects can be tracked at [Load Statistics](https://jenkins.princeton.edu/computer/perseus_kfelker/load-statistics).

#### Summary and comparison of build environments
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

[**Travis CI: Building Pull Requests**](https://docs.travis-ci.com/user/pull-requests/)

- This setting is toggled by **Build pushed pull requests** switch on the [Travis CI athena settings]( https://travis-ci.com/PrincetonUniversity/athena/settings)
- Travis will only build a pull request if it can be merged without a merge conflict. Be sure to resolve any conflicts or rebase against the upstream (typically `master`) branch.
- The pull request builder will always clone the latest version of a PR-- even if that changes between jobs in a build due to a new commit on the target branch or base branch.
- The testing scripts can refer to the environment variable `$TRAVIS_PULL_REQUEST` to create conditional test steps. Similarly, `$TRAVIS_BRANCH` can be used, but it should not be relied upon in pull request builds.
- Currently, Travis CI is setup with Auto Cancellation of both branch and pull request builds. When new commits trigger builds in either queue, any builds currently waiting in the queue are cancelled.

[**Jenkins pull request builder plugin**](https://wiki.jenkins.io/display/JENKINS/GitHub+pull+request+builder+plugin)

The [@buildbot-princeton](https://github.com/buildbot-princeton) user is a bot on GitHub that interfaces with the Jenkins server at Princeton. It must always have Write access as a Collaborator in the repo in order to function properly. This bot may post comments on pull requests, and it will listen to replies in the comments from Jenkins project administrators and whitelisted users. The special command syntax is:
* "ok to test" to accept this pull request for testing
* "test this please" for a one time test run
* "add to whitelist" to add the author to the whitelist
* "retest this please" to start a new build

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

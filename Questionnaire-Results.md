# Summary

## Post-Processing Analysis of Responces

| Attribute | Count | Sample | Percentage |
| --- | --- | --- | --- |
| Number of CMake Users | 41 | 50 | 82% |
| Number of CMake Users who have used or know Docker | 35 | 41 | 85.36% |
| Number of CMake Users who have used or know Docker and want the integration | 32 | 35 | 91.42% |
| Number of CPack Users | 27 | 50 | 54% |
| Number of CPack Users who have used or know Docker | 24 | 27 | 88.88% |
| Number of CPack Users who have used or know Docker and want the integration | 17 | 24 | 70.83% |

## Generic Questions

### Have you used CMake before?

| Question | Count | Percentage |
| --- | --- | --- |
| Yes, as an end-user | 30 | 60% |
| Yes, as a developer | 31 | 62% |
| Yes, as a package maintainer | 13 | 26% |
| No | 9 | 18% |

### Have you used CPack before?

| Question | Count | Percentage |
| --- | --- | --- |
| Yes, as an end-user | 15 | 30% |
| Yes, as a developer | 20 | 40% |
| Yes, as a package maintainer | 8 | 16% |
| No | 23 | 46% |

### Have you used Docker before?

| Question | Count | Percentage |
| --- | --- | --- |
| Yes | 19 | 38% |
| No, but I have heard of it | 20 | 40% |
| No | 11 | 22% |

## CPack Docker Integration

### Do you think Docker integration in CPack is a useful feature?

| Question | Count | Percentage |
| --- | --- | --- |
| Yes | 28 | 56% |
| No | 6 | 12% |
| Don't know | 16 | 32% |

### Would you want this feature to be officially supported in CPack or as a standalone plugin?

| Question | Count | Percentage |
| --- | --- | --- |
| Officially Supported | 24 | 48% |
| Standalone Plugin | 7 | 14% |
| Don't know | 19 | 38% |

### What functionality would you consider to be useful in this feature (CPack/Docker)?

* Anything that helps making deployment quick and simple. Help iterations.
* A way to distribute an application, with dependencies included, in an otherwise clean docker container A possible easy way to upload the docker container to docker hub
* 1. Use docker as environment to create a clean package 2. Use CPack to create focker images that can be puslished to a docker registry
* A way to create docker conatiner using CPack i.e. a docker CPack generator just as there is a Deb or RPM generator.
* It is not clear what you want to achieve. Debian/Ubuntu advocate the use of pbuilder. Why not staying this way?
* Documentation
* Also include Dockerfile for development environment
* Just generating a Dockerfile is not really that useful. a) either the dockerfile will apt-get dependencies and "ADD" the built executable from the host, then the tool is not really needed (dockerfile does not really change and can/should be part of programs sources). b) or the dockerfile will actually build the program in the container. which results in container with gcc and -dev packages of dependencies installed (not really what you want in container deployed to production).

## CMake Docker Integration

### Do you think Docker integration in CMake is a useful feature?

| Question | Count | Percentage |
| --- | --- | --- |
| Yes | 37 | 74% |
| No | 2 | 4% |
| Don't know | 11 | 22% |

### Would you want this feature to be officially supported in CMake or as a standalone plugin?

| Question | Count | Percentage |
| --- | --- | --- |
| Officially Supported | 25 | 50% |
| Standalone Plugin | 11 | 22% |
| Don't know | 14 | 28% |

### What functionality would you consider to be useful in this feature (CMake/Docker)?

* - First docker container is provisioned with a build system (cmake / cpack etc) - Based on configuration it will pull the source codes, and will build, for multiple target systems using cross-compilation toolchains
* Multiplatform testing
* I won't be using this myself, and I don't think it's something to be encouraged for official support in cmake. I do not want to see source packages becoming dependent upon cmake because it - ties us into only being able to build on specific platforms with docker support - greatly restricts our flexibility of how we build - and docker is just one of many virtualisation technologies, and really, not even a particularly great one I think this is "solving" the problem at the wrong point in the software stack. Run cmake inside the container.
* It may be even better to make it a separate tool (allow building packages for old distributions - e.g. centos/debian that would take long time to get new cmake or the plugin). It would be nice to allow building packages for windows (mingw-gcc for building, wine for unit tests and nsis for packaging), or from windows (driving a docker in linux vm). There is the issue of how to describe build-time and run-time depencencies in CMakeLists.txt (for different distributions, different package names, etc..). It probably has to support "superbuilds" (using ExternalProject_Add to build dependencies and the developed software itself) - packages built for older distributions often need their own copies of newer libraries (in /opt/...)
* Anything helping with dependency management would help in a major way. Dependency management in cases where you are exploring your problem is a major issue and makes me lose months on non-productive non-domain-specific work. I don't have a specific idea but I think if you can shortcut the time I spend changing dependencies version, patches, or remove/add dependencies, it would help A LOT
* Do multiple builds in parallel, e.g on a debian, Ubuntu, fedora, ... environment with a single command. Also build against different versions of a distribution.
* documentation
* Easy way to support various arch. and setup. We can configure & compile & test a CMake built application inside a docker container more easily.
* The ability to easially run several different docker containers - I support more than one OS from the same source code. The ability to run tests (QEMU?) when cross compiling. I often build on x86 targeting ARM, and I would like to know if my tests pass. Controlled libraries and compilers is important, this is what docker gives us
* Do not know.
* as before

## Number of daily responses

| Date | Count | 
| --- | --- | --- |
| Aug 26, 2015 | 11 |
| Aug 27, 2015 | 11 |
| Aug 28, 2015 | 17 |
| Aug 29, 2015 | 1 |
| Aug 30, 2015 | 3 |
| Aug 31, 2015 | 2 |
| Sep 1, 2015 | 0 |
| Sep 2, 2015 | 1 |
| Sep 3, 2015 | 0 |
| Sep 4, 2015 | 0 |
| Sep 5, 2015 | 0 |
| Sep 6, 2015 | 2 |
| Sep 7, 2015 | 0 |
| Sep 8, 2015 | 1 |
| Sep 9, 2015 | 1 |
## Welcome to the CMake/CPack Docker Integration wiki!


### Introduction

[CMake](http://www.cmake.org/) is the most popular open source build tool. It provides the ability to compile source code in a common way on different operating systems, linking dependencies and libraries in an agnostic way to the system and the compiler. Its widespread in the open source community is anything but random/lucky, as it has provided the developers with the ability to address the growing software unified across all platforms (POSIX-compliant, Windows, and OSX). Through modules, CMake provides usability that exceeds the limits of a simple build tool, such as project packaging (CPack), easy unit testing, code quality and coverage tools, etc.

[Docker](https://www.docker.com/) allows you to package an application with all of its dependencies into a standardized unit for software development. Docker containers wrap up a piece of software in a complete filesystem that contains everything it needs to run: code, runtime, system tools, system libraries – anything you can install on a server. This guarantees that it will always run the same, regardless of the environment it is running in. At first sight, Docker appears to have many similarities with Virtual Machines, but internally works completely different and does not have many of the disadvantages they have. So far, Docker has been successfully applied in horizontal scaling systems and cloud services. Also, Continuous Integration and Continuous Deployment services have begun to use Docker in place of Virtual Machines.

### Featured Project

[CPack](http://www.cmake.org/cmake/help/v2.8.8/cpack.html) is one of CMake’s modules, that can also work independently, and provides automatic project packaging capabilities in several different package templates. Until this day, CPack provides packaging capabilities for deb packages (debian-based systems), rpm packages (redhat-based systems), simple zip/tar/gz/bz compressed packages and setup files for Windows/OSX. Goal of this project is the integration of Docker in CMake and CPack, initially as new packaging method, and then as a method to change the workflow of the programmer.

1. Docker integration in CPack for instant project packaging.
2. Docker integration in CMake for project compiling and checking.
   * Automated compilation in different versions and different distributions.
   * Proper project dependencies check.
   * Automated native package building with proper dependencies checking and linking without the need of virtual machines.
   * Easy horizontal scaling and installation on multiple systems.

Check [here](https://github.com/ellak-monades-aristeias/CMake-Docker/wiki/Objectives) the objectives of the project in more detail.

### Usability

This project is expected to have great usability in the field of software development. It should significantly influence the community of software maintainers (Package Maintainers) and the software development community (Software Developers). Specifically small development teams will be able to provide packages for all distributions and operating systems easily and to test their software without having to maintain many virtual systems.
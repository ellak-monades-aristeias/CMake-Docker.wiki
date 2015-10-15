# Documentation

To use docker in CPack you must

``` CMake
SET(CPACK_GENERATOR "DOCKER")
INCLUDE(CPack)
```

This way CMake automatically calls cpack upon compilation and builds the dockerfile. There are some CPack Variables defined specifically for docker. You can read more information on those variables [here](https://github.com/ellak-monades-aristeias/CMake-Docker/wiki/CPackDocker).

To use docker with CMake you must include the following in your CMakeLists.txt file

``` CMake
include(CMakeDocker)
create_dockerfile(TARGET "ubuntu")
```
This macro creates a dockerfile for the given target base image.

If you want to create the container as well, you use the create_container macro

``` CMake
include(CMakeDocker)
create_container(
	TARGET "ubuntu"
	TAG "${PROJECT_NAME}"
)
```

which builds the container image and gives it the tag name you have specified. You can also automatically upload the image to dockerhub, by specifying the optional parameter 'UPLOAD' and you can automatically delete the container from your local machine by specifying the optional parameter 'DELETE'.

If the 'UPLOAD' parameter is set, the user must also set his username in the dockerhub registry, by specifying it with the optional 'USERNAME' parameter of the macro.

Using these macros, cmake automatically creates a dockerfile or a dockerimage for **development**. If CPack_Docker variables are defined, these are passed on to the generated development image, which can be used to automate the building, testing and packaging of the project.

## Examples

``` CMake
# CPack Example: User-selectable Installation Components
#
# In this example, we have a simple library (mylib) with an example
# application (mylibapp). We create a binary installer (a CPack Generator)
# which supports CPack components.

cmake_minimum_required(VERSION 2.8.3.20101130 FATAL_ERROR)
project(CMakeDockerTest)

# Use GNUInstallDirs in order to enforce lib64 if needed
include(GNUInstallDirs)

# Create the mylib library
add_library(mylib mylib.cpp)

# Create the mylibapp application
add_executable(mylibapp mylibapp.cpp)
target_link_libraries(mylibapp mylib)

# Duplicate of mylibapp application
# which won't be put in any component (?mistake?)
add_executable(mylibapp2 mylibapp.cpp)
target_link_libraries(mylibapp2 mylib)

# Create installation targets. Note that we put each kind of file
# into a different component via COMPONENT. These components will
# be used to create the installation components.
install(TARGETS mylib
  ARCHIVE
  DESTINATION ${CMAKE_INSTALL_LIBDIR}
  COMPONENT libraries)

install(TARGETS mylibapp
  RUNTIME
  DESTINATION bin
  COMPONENT applications)

install(FILES mylib.h
        DESTINATION include
        COMPONENT headers)

include(CMakeDocker)
create_dockerfile(TARGET "ubuntu")
```

This creates a dockerfile for ubuntu:latest base image.

``` CMake
# CPack Example: User-selectable Installation Components
#
# In this example, we have a simple library (mylib) with an example
# application (mylibapp). We create a binary installer (a CPack Generator)
# which supports CPack components.

cmake_minimum_required(VERSION 2.8.3.20101130 FATAL_ERROR)
project(CMakeDockerTest)

# Use GNUInstallDirs in order to enforce lib64 if needed
include(GNUInstallDirs)

# Create the mylib library
add_library(mylib mylib.cpp)

# Create the mylibapp application
add_executable(mylibapp mylibapp.cpp)
target_link_libraries(mylibapp mylib)

# Duplicate of mylibapp application
# which won't be put in any component (?mistake?)
add_executable(mylibapp2 mylibapp.cpp)
target_link_libraries(mylibapp2 mylib)

# Create installation targets. Note that we put each kind of file
# into a different component via COMPONENT. These components will
# be used to create the installation components.
install(TARGETS mylib
  ARCHIVE
  DESTINATION ${CMAKE_INSTALL_LIBDIR}
  COMPONENT libraries)

install(TARGETS mylibapp
  RUNTIME
  DESTINATION bin
  COMPONENT applications)

install(FILES mylib.h
        DESTINATION include
        COMPONENT headers)

include(CMakeDocker)
create_container(
	TARGET "ubuntu"
	TAG "${PROJECT_NAME}"
)
```

This creates the dockerfile **and** creates the docker image.
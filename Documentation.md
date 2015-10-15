# Documentation

To use docker in CPack you must

``` CMake
SET(CPACK_GENERATOR "DOCKER")
INCLUDE(CPack)
```

This way CMake automatically calls cpack upon compilation and builds the dockerfile. There are some CPack Variables defined specifically for docker. You can read more information on those variables [here]()
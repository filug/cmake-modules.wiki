# cpplint

## Usage

Include CMake module

    include(cmake-modules/cpplint.cmake)

Append each directory with source code files via ````cpplint_add_subdirectory```` function

    cpplint_add_subdirectory(core)
    cpplint_add_subdirectory(plugins)

Each added directory will be scanned recursively so it is need to append each subdirectories - only the first one should be added.

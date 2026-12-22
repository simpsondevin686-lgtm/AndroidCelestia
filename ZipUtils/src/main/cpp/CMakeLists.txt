cmake_minimum_required(VERSION 3.13)
project(ZipUtils LANGUAGES C CXX)

# Speedups: use ccache if available and strip debug info from RelWithDebInfo builds.
find_program(CCACHE_PROGRAM ccache)
if(CCACHE_PROGRAM)
    set(CMAKE_C_COMPILER_LAUNCHER "${CCACHE_PROGRAM}")
    set(CMAKE_CXX_COMPILER_LAUNCHER "${CCACHE_PROGRAM}")
endif()
if(CMAKE_BUILD_TYPE STREQUAL "RelWithDebInfo")
    set(CMAKE_C_FLAGS_RELWITHDEBINFO "-O3 -DNDEBUG" CACHE STRING "" FORCE)
    set(CMAKE_CXX_FLAGS_RELWITHDEBINFO "-O3 -DNDEBUG" CACHE STRING "" FORCE)
endif()

set(THIRD_PARTY_DIR "${CMAKE_SOURCE_DIR}/../../../../dependencies")
set(THIRD_PARTY_LIB_DIR "${THIRD_PARTY_DIR}/libs")
set(THIRD_PARTY_INCLUDE_DIR "${THIRD_PARTY_DIR}/include")

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include_directories(
        ${THIRD_PARTY_INCLUDE_DIR}/libzip
)

add_link_options("LINKER:--build-id=none")

add_library(libzip STATIC IMPORTED)
set_target_properties(libzip PROPERTIES IMPORTED_LOCATION ${THIRD_PARTY_LIB_DIR}/${CMAKE_ANDROID_ARCH_ABI}/libzip.a)

find_library(
        log-lib
        log )

add_library(
        ziputils
        SHARED
        ZipUtils.cpp )

target_link_libraries(
        ziputils
        z
        libzip
        ${log-lib} )

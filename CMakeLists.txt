cmake_minimum_required(VERSION 3.10)

project(jetson_multimedia VERSION 1.0.0 LANGUAGES CXX)

# Set C++ standard
set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Support for cross-compilation
# Usage: cmake -DCMAKE_TOOLCHAIN_FILE=/path/to/toolchain.cmake ..
# Or:    cmake -DCMAKE_CXX_COMPILER=aarch64-linux-gnu-g++ ..

# Build shared library by default
option(BUILD_SHARED_LIBS "Build shared libraries" ON)

# Installation directories
set(CMAKE_INSTALL_PREFIX "${CMAKE_CURRENT_BINARY_DIR}/install")
set(INSTALL_LIB_DIR "${CMAKE_INSTALL_PREFIX}/lib" CACHE PATH "Installation directory for libraries")
set(INSTALL_INCLUDE_DIR "${CMAKE_INSTALL_PREFIX}/include" CACHE PATH "Installation directory for headers")

# Collect all source files
file(GLOB SOURCES "${CMAKE_SOURCE_DIR}/src/*.cpp")

# Create the shared library
add_library(${PROJECT_NAME} SHARED ${SOURCES})

# Set library properties
set_target_properties(${PROJECT_NAME} PROPERTIES INSTALL_RPATH "$ORIGIN/../lib")
# Find required system libraries
find_package(Threads REQUIRED)

target_include_directories(${PROJECT_NAME} PUBLIC
    ${CMAKE_SOURCE_DIR}/include
)

# Try to find optional dependencies (these may be present on Jetson platform)
find_library(V4L2_LIBRARY v4l2 PATHS /usr/lib /usr/local/lib)
if(V4L2_LIBRARY)
    target_link_libraries(jetson_multimedia PUBLIC ${V4L2_LIBRARY})
    message(STATUS "Found v4l2 library: ${V4L2_LIBRARY}")
endif()

find_library(JPEG_LIBRARY jpeg PATHS /usr/lib /usr/local/lib)
if(JPEG_LIBRARY)
    target_link_libraries(jetson_multimedia PUBLIC ${JPEG_LIBRARY})
    message(STATUS "Found jpeg library: ${JPEG_LIBRARY}")
endif()

find_library(EGL_LIBRARY EGL PATHS /usr/lib /usr/local/lib)
if(EGL_LIBRARY)
    target_link_libraries(jetson_multimedia PUBLIC ${EGL_LIBRARY})
    message(STATUS "Found EGL library: ${EGL_LIBRARY}")
endif()

find_library(GLES_LIBRARY GLESv2 PATHS /usr/lib /usr/local/lib)
if(GLES_LIBRARY)
    target_link_libraries(jetson_multimedia PUBLIC ${GLES_LIBRARY})
    message(STATUS "Found GLESv2 library: ${GLES_LIBRARY}")
endif()

find_library(DRM_LIBRARY drm PATHS /usr/lib /usr/local/lib)
if(DRM_LIBRARY)
    target_link_libraries(jetson_multimedia PUBLIC ${DRM_LIBRARY})
    target_include_directories(jetson_multimedia PRIVATE /usr/include/libdrm)
    message(STATUS "Found drm library: ${DRM_LIBRARY}")
endif()

# Add additional Jetson-specific libraries if available
find_library(NVBUFSURFACE_LIBRARY nvbufsurface PATHS /usr/lib/aarch64-linux-gnu/tegra /usr/lib)
if(NVBUFSURFACE_LIBRARY)
    target_link_libraries(jetson_multimedia PUBLIC ${NVBUFSURFACE_LIBRARY})
    message(STATUS "Found nvbufsurface library: ${NVBUFSURFACE_LIBRARY}")
endif()

find_library(NVBUFSURFTRANSFORM_LIBRARY nvbufsurftransform PATHS /usr/lib/aarch64-linux-gnu/tegra /usr/lib)
if(NVBUFSURFTRANSFORM_LIBRARY)
    target_link_libraries(jetson_multimedia PUBLIC ${NVBUFSURFTRANSFORM_LIBRARY})
    message(STATUS "Found nvbufsurftransform library: ${NVBUFSURFTRANSFORM_LIBRARY}")
endif()

target_link_directories(jetson_multimedia PUBLIC /usr/lib/aarch64-linux-gnu/nvidia)
target_link_libraries(jetson_multimedia PUBLIC nvjpeg nvosd X11)
# Compiler flags
target_compile_options(jetson_multimedia PUBLIC
    -Wall
    -Wextra
    -fPIC
)

# Installation rules
install(TARGETS jetson_multimedia
    LIBRARY DESTINATION ${INSTALL_LIB_DIR}
    ARCHIVE DESTINATION ${INSTALL_LIB_DIR}
    RUNTIME DESTINATION bin
)

# Install all header files while preserving directory structure
install(DIRECTORY ${CMAKE_SOURCE_DIR}/include/
    DESTINATION ${INSTALL_INCLUDE_DIR}
    FILES_MATCHING
    PATTERN "*.h"
    PATTERN "*.hpp"
)

# Create pkg-config file for easy linking
configure_file(
    "${CMAKE_SOURCE_DIR}/jetson_multimedia.pc.in"
    "${CMAKE_BINARY_DIR}/jetson_multimedia.pc"
    @ONLY
)

install(FILES "${CMAKE_BINARY_DIR}/jetson_multimedia.pc"
    DESTINATION ${INSTALL_LIB_DIR}/pkgconfig
)

# Print configuration summary
message(STATUS "")
message(STATUS "==================================================")
message(STATUS "Configuration Summary:")
message(STATUS "  Project Name:        ${PROJECT_NAME}")
message(STATUS "  Version:             ${PROJECT_VERSION}")
message(STATUS "  Build Type:          ${CMAKE_BUILD_TYPE}")
message(STATUS "  C++ Compiler:        ${CMAKE_CXX_COMPILER}")
message(STATUS "  C++ Standard:        ${CMAKE_CXX_STANDARD}")
message(STATUS "  Install Prefix:      ${CMAKE_INSTALL_PREFIX}")
message(STATUS "  Library Install Dir: ${INSTALL_LIB_DIR}")
message(STATUS "  Include Install Dir: ${INSTALL_INCLUDE_DIR}")
message(STATUS "==================================================")
message(STATUS "")


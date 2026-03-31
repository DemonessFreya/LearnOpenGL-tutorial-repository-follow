cmake_minimum_required(VERSION 3.22)
project(main)

# Set the C++ standard
set(CMAKE_CXX_STANDARD 20)

# Set source files
set(SOURCES src/main.cpp src/glad.c)

# Define include directories
include_directories(include)

# Define the output directory for the executable
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

# Define the executable
add_executable(main ${SOURCES})

# Fetch and link libraries
include(FetchContent)

FetchContent_Declare(
    glfw
    GIT_REPOSITORY https://github.com/glfw/glfw.git
    GIT_TAG b00e6a8a88ad1b60c0a045e696301deb92c9a13e
)

FetchContent_Declare(
    glm
    GIT_REPOSITORY https://github.com/g-truc/glm.git
    GIT_TAG e7970a8b26732f1b0df9690f7180546f8c30e48e
)

FetchContent_Declare(
    assimp
    GIT_REPOSITORY https://github.com/assimp/assimp.git
    GIT_TAG 8ff005570af857ea4edef31c2c3a033aec5c25bd
)

FetchContent_MakeAvailable(glfw glm assimp)

# Link libraries to the executable
target_link_libraries(main PRIVATE glfw glm assimp)

# List of shader files to copy
set(SHADERS_TO_COPY
    "${CMAKE_SOURCE_DIR}/shaders/shader.vert"
    "${CMAKE_SOURCE_DIR}/shaders/shader.frag"
)

# List of resource directories to copy
set(RESOURCE_DIR_TO_COPY
    "${CMAKE_SOURCE_DIR}/resources"
)

# Copy shader files to the bin/ directory
add_custom_command(TARGET main POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E make_directory "$<TARGET_FILE_DIR:main>/shaders"
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
        ${SHADERS_TO_COPY}
        "$<TARGET_FILE_DIR:main>/shaders/"
)

# Copy the resources directory to the bin/ directory
add_custom_command(TARGET main POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_directory
        ${RESOURCE_DIR_TO_COPY}
        "$<TARGET_FILE_DIR:main>/resources"
)

# Set RPATH for the executable
set_target_properties(main PROPERTIES
    BUILD_WITH_INSTALL_RPATH TRUE
    INSTALL_RPATH "$ORIGIN/lib"
    INSTALL_RPATH_USE_LINK_PATH TRUE
)

set(CMAKE_BUILD_RPATH "$ORIGIN/lib")

# Configure root_directory.h
configure_file(config/root_directory.h.in ${CMAKE_BINARY_DIR}/include/h/root_directory.h)
configure_file(config/root_directory.h.in ${CMAKE_BINARY_DIR}/../include/h/root_directory.h)
include_directories(${CMAKE_BINARY_DIR}/include)

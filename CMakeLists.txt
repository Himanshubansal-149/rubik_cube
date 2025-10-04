cmake_minimum_required(VERSION 3.10)
project(RubiksCube)

set(CMAKE_CXX_STANDARD 11)

# Include directories
include_directories("C:/msys64/ucrt64/include")

# Source files
set(SOURCE_FILES main.cpp RubiksCube.cpp solve.cpp display.cpp)

add_executable(RubiksCube ${SOURCE_FILES})

# Link libraries
link_directories("C:/msys64/ucrt64/lib")
target_link_libraries(RubiksCube glfw3 opengl32 glu32)

cmake_minimum_required(VERSION 3.14)
project(my_app LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(my_app main.cpp)
target_compile_options(my_app PRIVATE -Wall -Wextra)

# --- tests (only configured when BUILD_TESTING=ON, which is CMake default) ---
include(CTest)
if(BUILD_TESTING)
  include(FetchContent)
  FetchContent_Declare(
    googletest
    GIT_REPOSITORY https://github.com/google/googletest.git
    GIT_TAG        release-1.12.1
  )
  FetchContent_MakeAvailable(googletest)

  enable_testing()
  add_executable(my_app_tests tests/test_main.cpp)
  target_link_libraries(my_app_tests PRIVATE GTest::gtest_main)
  target_compile_options(my_app_tests PRIVATE -Wall -Wextra)

  include(GoogleTest)
  gtest_discover_tests(my_app_tests)
endif()

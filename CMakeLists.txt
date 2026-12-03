cmake_minimum_required(VERSION 3.14)

include_directories(include gtest)

add_definitions(-D_SILENCE_TR1_DEPRECATION_WARNINGS)
# BUILD
add_subdirectory(samples)
add_subdirectory(test)
add_subdirectory(gtest)
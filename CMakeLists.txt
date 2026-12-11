cmake_minimum_required(VERSION 3.24...4.4)

project(learncpp_exercises LANGUAGES CXX)

add_executable(scratch scratch/src/scratch.cpp)

set_target_properties(scratch PROPERTIES CXX_EXTENSIONS OFF)

target_compile_features(scratch PRIVATE cxx_std_20)

if(MSVC)
    target_compile_options(scratch PRIVATE /W4 /w44365 /external:W3 /WX /permissive- /Zc:__cplusplus)
else()
    target_compile_options(scratch PRIVATE -Wall -Wextra -Wsign-conversion -Wconversion -Weffc++ -Werror -pedantic-errors)
endif()

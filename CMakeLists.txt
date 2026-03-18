cmake_minimum_required(VERSION 3.25)

project(EmbeddedFramework
        VERSION 0.1.0
        LANGUAGES CXX)

add_executable(embedded-framework)

add_subdirectory(src)

target_compile_features(embedded-framework PRIVATE cxx_std_23)

target_compile_options(embedded-framework PRIVATE
        -Wall -Wextra -Wpedantic
)


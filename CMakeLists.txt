cmake_minimum_required(VERSION 3.20)

project(GitLockRepro LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(GitLockRepro
    main.cpp
    utils/utils.cpp
)

target_include_directories(GitLockRepro PRIVATE utils)
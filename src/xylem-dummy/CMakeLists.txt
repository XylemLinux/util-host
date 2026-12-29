cmake_minimum_required(VERSION 3.20)
project(xylem-dummy LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(xylem-dummy xylem-dummy.cpp)
install(TARGETS xylem-dummy RUNTIME DESTINATION bin)
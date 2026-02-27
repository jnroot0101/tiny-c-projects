cmake_minimum_required(VERSION 4.1)
project(tiny_c_projects C)

set(CMAKE_C_STANDARD 11)

add_executable(tiny_c_projects main.c
        daily_greetings.c)

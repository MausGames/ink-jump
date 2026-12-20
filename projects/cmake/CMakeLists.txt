cmake_minimum_required(VERSION 4.2)

set(BASE_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/../..)
set(ENGINE_DIRECTORY ${BASE_DIRECTORY}/../core-engine)

project(
    InkJump
    VERSION 1.0.0
    DESCRIPTION "Reflective precision platformer made on Mi'pu'mi day"
    HOMEPAGE_URL "https://www.maus-games.at"
    LANGUAGES C CXX
)

include(${ENGINE_DIRECTORY}/projects/cmake/shared.cmake)
core_add_executable(InkJump)

target_sources(
    InkJump PRIVATE
    ${BASE_DIRECTORY}/source/Arrow.cpp
    ${BASE_DIRECTORY}/source/Canvas.cpp
    ${BASE_DIRECTORY}/source/Game.cpp
    ${BASE_DIRECTORY}/source/Interface.cpp
    ${BASE_DIRECTORY}/source/Level.cpp
    ${BASE_DIRECTORY}/source/Path.cpp
    ${BASE_DIRECTORY}/source/Wall.cpp
    ${BASE_DIRECTORY}/source/application.cpp
    ${BASE_DIRECTORY}/source/main.cpp
)
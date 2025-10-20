# ######################################################################################################################
# CMAKE
# ######################################################################################################################
message(STATUS "CMAKE_VERSION      =${CMAKE_VERSION}")
message(STATUS "CMAKE_COMMAND      =${CMAKE_COMMAND}")
message(STATUS "CMAKE_CTEST_COMMAND=${CMAKE_CTEST_COMMAND}")
message(STATUS "CMAKE_CPACK_COMMAND=${CMAKE_CPACK_COMMAND}")
message(STATUS "CMAKE_EDIT_COMMAND =${CMAKE_EDIT_COMMAND}")
message(STATUS "CMAKE_MAKE_PROGRAM =${CMAKE_MAKE_PROGRAM}")

# ######################################################################################################################
# 项目设置
# ######################################################################################################################
cmake_minimum_required(VERSION 3.16 FATAL_ERROR)
get_filename_component(PROJECT_FOLDER_PATH ${CMAKE_CURRENT_LIST_FILE} PATH)
get_filename_component(PROJECT_FOLDER_NAME ${PROJECT_FOLDER_PATH} NAME)
project(${PROJECT_FOLDER_NAME} LANGUAGES C CXX DESCRIPTION "examples for ${PROJECT_FOLDER_NAME}")

# ######################################################################################################################
# 编译参数
# ######################################################################################################################
# 指定C语言标准
# 90(C89/C90) 99(C99) 11(C11) 17(C17)[V3.21] 23(C23)[V3.21]
set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED TRUE)
set(CMAKE_C_EXTENSIONS TRUE)

# 指定C++语言标准
# 98(C++98) 11(C++11) 14(C++14) 17(C++17)[V3.8] 20(C++20)[V3.12] 23(C++23)[V3.20] 26(C++26)[V3.25]
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED TRUE)
set(CMAKE_CXX_EXTENSIONS TRUE)

set(CMAKE_POSITION_INDEPENDENT_CODE TRUE)
set(CMAKE_EXPORT_COMPILE_COMMANDS TRUE)
set(CMAKE_INCLUDE_CURRENT_DIR TRUE)

# 设置默认编译类型为RelWithDebInfo，即 -o2 -g
if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
  set(CMAKE_BUILD_TYPE RelWithDebInfo CACHE STRING "Choose the type of build." FORCE)
  set_property(CACHE CMAKE_BUILD_TYPE PROPERTY STRINGS "Debug" "Release" "MinSizeRel" "RelWithDebInfo")
endif()

# ######################################################################################################################
# RPATH
# ######################################################################################################################
set(CMAKE_SKIP_RPATH OFF)
set(CMAKE_SKIP_BUILD_RPATH OFF)
set(CMAKE_SKIP_INSTALL_RPATH OFF)
set(CMAKE_CXX_LINK_FLAGS "-Wl,-disable-new-dtags")

# ######################################################################################################################
# External Project
# ######################################################################################################################
include(ExternalProject)
set_property(DIRECTORY PROPERTY EP_BASE ${CMAKE_SOURCE_DIR}/external_projects)

ExternalProject_Add(ep_readerwriterqueue
  GIT_REPOSITORY https://github.com/cameron314/readerwriterqueue.git
  GIT_TAG v1.0.7
  GIT_SHALLOW ON
  GIT_SUBMODULES_RECURSE ON
  UPDATE_DISCONNECTED ON
  INSTALL_DIR ${CMAKE_SOURCE_DIR}/libs/libreaderwriterqueue-v1.0.7
  CMAKE_ARGS
    -DCMAKE_INSTALL_PREFIX=<INSTALL_DIR>
)
ExternalProject_Get_Property(ep_readerwriterqueue INSTALL_DIR)

include_directories(${INSTALL_DIR}/include)
# ######################################################################################################################
# Targets
# ######################################################################################################################
file(GLOB_RECURSE SRC_FILES ${CMAKE_SOURCE_DIR}/sources/*.cpp)

include_directories(${CMAKE_SOURCE_DIR}/include)
foreach(SRC_FILE ${SRC_FILES})
  get_filename_component(TARGET_NAME ${SRC_FILE} NAME_WE)
  add_executable(${TARGET_NAME} ${SRC_FILE})
  add_dependencies(${TARGET_NAME} ep_readerwriterqueue)
endforeach()

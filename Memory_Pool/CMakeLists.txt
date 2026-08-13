# ????????
# project(MemoryPoolProject)

# ?è?? C++ ±ê×?
# set(CMAKE_CXX_STANDARD 11)
# set(CMAKE_CXX_STANDARD_REQUIRED True)

# ?·????????
# include_directories(include)

# ??????
# file(GLOB SRC_FILES "src/*.cpp")
# file(GLOB TEST_FILES "tests/*.cpp")

# ???????í????????????
add_executable(${PROJECT_NAME} ${SRC_FILES} ${TEST_FILES})

# ?í??±à??????
target_compile_options(${PROJECT_NAME} PRIVATE -g -pthread)

# Link libraries
# target_link_libraries(${PROJECT_NAME} pthread)

# Link libraries (if any)
# target_link_libraries(${PROJECT_NAME} <library_name>)
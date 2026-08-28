file(GLOB_RECURSE PROJECT_SOURCES CONFIGURE_DEPENDS
  ${CMAKE_CURRENT_SOURCE_DIR}/src/*.cpp
)

add_executable(project-name ${PROJECT_SOURCES})

target_link_libraries(project-name PRIVATE project_flags)

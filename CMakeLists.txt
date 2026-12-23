cmake_minimum_required(VERSION 3.28...4.5)

project(scapix_jni_example2 LANGUAGES CXX)

add_executable(example2)

file(GLOB_RECURSE sources CONFIGURE_DEPENDS "source/*")
source_group(TREE "${CMAKE_CURRENT_SOURCE_DIR}" FILES ${sources})

target_sources(example2 PRIVATE ${sources})
target_include_directories(example2 PRIVATE "source")

find_package(ScapixJavaAPI REQUIRED)
target_link_libraries(example2 PRIVATE scapix::java_api)

# Windows: jvm.dll is not on PATH by default.

set(run_env)

if(WIN32)
  find_path(JVM_DLL_PATH NAMES "jvm.dll" PATHS "${JAVA_INCLUDE_PATH}/../jre/bin/server" "${JAVA_INCLUDE_PATH}/../bin/server" NO_DEFAULT_PATH)

  if(JVM_DLL_PATH)
    set_target_properties(example2 PROPERTIES VS_DEBUGGER_ENVIRONMENT "PATH=%PATH%;${JVM_DLL_PATH}")
    set(run_env --modify "PATH=path_list_prepend:${JVM_DLL_PATH}")
  endif()
endif()

set_property(DIRECTORY PROPERTY VS_STARTUP_PROJECT example2)

# Runs on every build.

add_custom_target(run ALL
  COMMAND ${CMAKE_COMMAND} -E env ${run_env} $<TARGET_FILE:example2>
  WORKING_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}
  COMMENT "Running example2"
  USES_TERMINAL
  VERBATIM
)

add_dependencies(run example2)

cmake_minimum_required(VERSION 3.22)
project(neon)
set(CMAKE_CXX_STANDARD 17)

set(GLUE ${ANDROID_NDK}/sources/android/native_app_glue)
add_library(glue STATIC ${GLUE}/android_native_app_glue.c)
target_include_directories(glue PUBLIC ${GLUE})

add_library(neon SHARED main.cpp)
target_compile_definitions(neon PRIVATE VK_USE_PLATFORM_ANDROID_KHR)
set_property(TARGET neon APPEND_STRING PROPERTY LINK_FLAGS " -u ANativeActivity_onCreate")
target_link_libraries(neon glue android vulkan log)

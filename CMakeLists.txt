cmake_minimum_required(VERSION 3.16)
project(stb_image LANGUAGES C VERSION 2.30)

# ---- Header-only target ----
# Consumers using this must #define STB_IMAGE_IMPLEMENTATION in exactly one TU.
add_library(stb_image_headers INTERFACE)
add_library(stb_image::headers ALIAS stb_image_headers)

target_include_directories(stb_image_headers INTERFACE
      $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
      $<INSTALL_INTERFACE:include>
  )

# ---- Pre-compiled target ----
# Bundles the implementation. Consumers just link and #include <stb_image.h>.
add_library(stb_image STATIC stb_image.c)
add_library(stb_image::stb_image ALIAS stb_image)

target_link_libraries(stb_image PUBLIC stb_image_headers)

# Third-party code — don't subject it to the consumer project's warning flags.
if(MSVC)
  target_compile_options(stb_image PRIVATE /w)
else()
  target_compile_options(stb_image PRIVATE -w)
endif()

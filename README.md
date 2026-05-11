# stb_image

CMake-friendly distribution of [`stb_image.h`](https://github.com/nothings/stb/blob/master/stb_image.h)  
 by Sean Barrett. Unmodified upstream header, wrapped in a `CMakeLists.txt` so it  
 drops into CMake projects as a submodule or `add_subdirectory` target.

**Upstream:** <https://github.com/nothings/stb>  
 **Pinned:** `stb_image.h` v2.30 (commit `013ac3b`, 2024-05-31)

Not affiliated with the upstream project.

## Usage

Add as a submodule:

```sh
git submodule add https://github.com/vicarsen/stb_image.git vendor/stb_image
```

In your CMakeLists.txt:

```cmake
add_subdirectory(vendor/stb_image)
```

Then link one of two targets:

### stb_image::stb_image — precompiled

The implementation is built into a static library. Just link and include.

```cmake
target_link_libraries(my_app PRIVATE stb_image::stb_image)
```

### stb_image::headers — header-only

You provide the implementation translation unit yourself.

```cmake
target_link_libraries(my_app PRIVATE stb_image::headers)
```

In exactly one .cpp or .c file in your project:

```c
#define STB_IMAGE_IMPLEMENTATION
#include <stb_image.h>
```

Defining STB_IMAGE_IMPLEMENTATION in more than one translation unit will
cause multiple-definition link errors.

## License

stb_image.h is dual-licensed under the MIT License and the Unlicense (public
domain). The full notice is preserved at the bottom of the header and in
LICENSE. The CMakeLists.txt and this README are released under
the same terms.

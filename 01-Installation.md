You can use LinaVG by either statically linking against LinaVG library or compiling it along with your source code. Please refer to [Releases](https://github.com/inanevin/LinaVG/releases/) for both the source code and pre-built binaries. LinaVG depends on FreeType for font loading.

### Linking against pre-built libraries:

If you are going to use text drawing:

* Link against FreeType. Binary and include files are given in the Release package.
* Link against LinaVG.
* ```#define LINAVG_TEXT_SUPPORT``` before including LinaVG: ```#include <LinaVG/LinaVG.hpp>```

If you are **not** going to use text drawing:

* Link against LinaVG.

Example in CMake:

```shell
target_include_directories(${PROJECT_NAME} PUBLIC ${CMAKE_SOURCE_DIR}/vendor/freetype/include)
target_include_directories(${PROJECT_NAME} PUBLIC ${CMAKE_SOURCE_DIR}/vendor/LinaVG/include)
target_link_libraries(${PROJECT_NAME}
 PUBLIC ${CMAKE_SOURCE_DIR}/vendor/freetype/lib/${TARGET_ARCHITECTURE}/$<CONFIGURATION>/freetype.lib
 PUBLIC ${CMAKE_SOURCE_DIR}/vendor/LinaVG/lib/${TARGET_ARCHITECTURE}/$<CONFIGURATION>/LinaVG.lib
)
```

If you wish to manually built FreeType, you can find the correct version by checking [Lina Dependencies repository.](https://github.com/inanevin/LinaDependencies/tree/dev_linavg)

### Compiling LinaVG alongside your application:

- Include LinaVG source files to your application appropriately.
- `LINAVG_TEXT_SUPPORT` if you want to use Text Rendering. Doing this will force you to link your application against FreeType.

In both cases, you can define `LINAVG_TEXT_SUPPORT` before including LinaVG, but it's recommended to add them as compile options globally/project-wide.
If you manually define them, make sure you define them everywhere you include LinaVG.

# Running Examples

If you'd like to browse the example application, you can just download the git repository and build it using CMake. Example application uses GLFW for window management, OpenGL for app and LinaVG backend, and Glad for loading function pointers.

```shell

# Clone LinaVG
git clone https://github.com/inanevin/LinaVG

# Create a directory for solution directory
mkdir build_x64

# Navigate to directory
cd build_x64

# Build LinaVG w/ GL backend & examples
cmake ../ -DLINAVG_BUILD_EXAMPLES=ON -DLINAVG_BACKEND_GL=ON -G "Visual Studio 17 2022" -A "x64"

# After the project files are built, you can build the project via
cmake --build . --target ALL_BUILD
```

Building with CMake also downloads the necessary dependency binaries (FreeType and Glad for LinaVG, GLFW for the example application). If you choose to build the examples via another method, make sure to get the dependencies from [Lina Dependencies repository.](https://github.com/inanevin/LinaDependencies/tree/linavg)


## Additional CMake configurations:

* LINAVG_BUILD_EXAMPLES - ON by default
* LINAVG_TEXT_SUPPORT - ON by default

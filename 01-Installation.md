
You can use LinaVG by either statically linking against LinaVG library or compiling it along with your source code. Please refer to [Releases](https://github.com/inanevin/LinaVG/releases/) for both the source code and pre-built binaries. LinaVG depends on FreeType for font loading and Glad for OpenGL function pointers when OpenGL backend is enabled. 

On Github, 3 packages are provided:

- LinaVG static pre-built binaries with GL Backend enabled.
- LinaVG static pre-build binaries with no backend. This means you have to implement your own custom GUI Backend for drawing. Check out [Custom Backens](https://github.com/inanevin/LinaVG/wiki/12-GL-Backend-and-Custom-Backends).
- Source code for compiling & building on your own, or directly including into your own application.

In order to use LinaVG in your application, you need to:

* Link against FreeType. (If you are using a LinaVG binary built with LINAVG_TEXT_SUPPORT option)
* Link against Glad (or have the source ready in your project's include directories). (If you are using a LinaVG binary built with LINAVG_BACKEND_GL option)
* Link against LinaVG.
(also of course include their include directories)

Example in CMake:

```shell
target_include_directories(${PROJECT_NAME} PUBLIC ${CMAKE_SOURCE_DIR}/vendor/freetype/include)
target_include_directories(${PROJECT_NAME} PUBLIC ${CMAKE_SOURCE_DIR}/vendor/glad/include)
target_include_directories(${PROJECT_NAME} PUBLIC ${CMAKE_SOURCE_DIR}/vendor/LinaVG/include)
target_link_libraries(${PROJECT_NAME}
 PUBLIC ${CMAKE_SOURCE_DIR}/vendor/freetype/lib/${TARGET_ARCHITECTURE}/$<CONFIGURATION>/freetype.lib
 PUBLIC ${CMAKE_SOURCE_DIR}/vendor/glad/lib/${TARGET_ARCHITECTURE}/$<CONFIGURATION>/glad.lib
 PUBLIC ${CMAKE_SOURCE_DIR}/vendor/LinaVG/lib/${TARGET_ARCHITECTURE}/$<CONFIGURATION>/LinaVG.lib
)
```

The correct pre-built binaries for FreeType and Glad are distributed alongside LinaVG binaries in releases. If you wish to manually build FreeType and Glad, used source versions for them are available in [Lina Dependencies repository.](https://github.com/inanevin/LinaDependencies/tree/dev_linavg)

If you are compiling LinaVG along with your own application, you need to define:

- `LINAVG_TEXT_SUPPORT` if you want to use Text Rendering. Doing this will force you to link your application against FreeType.
- `LINAVG_BACKEND_GL` if you want to use the GL Backend. Doing this will force you to either link your application against Glad or have Glad include directory available in your project.


You can define these macros before including LinaVG, but it's recommended to add them as compile options globally/project-wide.
If you manually define them, make sure you define them everywhere you include LinaVG.

```
#define LINAVG_TEXT_SUPPORT
#include <LinaVG/LinaVG.hpp>
```

# Running Examples

If you'd like to browse the example application, you can just download the git repository and build it using CMake.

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
* LINAVG_BACKEND_GL - ON by default
* LINAVG_TEXT_SUPPORT - ON by default

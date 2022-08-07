
You can use LinaVG by either statically linking against LinaVG library or compiling it along with your source code. Please refer to [Releases](https://github.com/inanevin/LinaVG/releases/) for both the source code and pre-built binaries. LinaVG depends on FreeType for font loading and Glad for OpenGL function pointers when OpenGL backend is enabled. 

In order to use LinaVG in your application, you need to:

* Link against FreeType. (If you are using a LinaVG binary built with LINAVG_TEXT_SUPPORT option)
* Link against Glad. (If you are using a LinaVG binary built with LINAVG_BACKEND_GL option)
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

The correct pre-built binaries for FreeType and Glad are distributed alongside LinaVG binaries in releases. If you'd like to compile LinaVG along with your own source code, you still need to link your application against FreeType and Glad. You can grab the pre-built binaries for FreeType and Glad, then include the src & include directories of LinaVG within your own build system & compile it along with your application. If you wish to manually build FreeType and Glad, used source versions for them are available in [Lina Dependencies repository.](https://github.com/inanevin/LinaDependencies/tree/linavg)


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

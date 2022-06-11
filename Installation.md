# Repository

The repository contains both LinaVG source as well as an Example application using OpenGL & GLFW backend. You can clone the whole repository and build it using CMake.

```shell

# Clone Lina Engine
git clone https://github.com/inanevin/LinaVG

```
Generate the project files & build

```shell
# Create a directory for solution directory
mkdir build_x64

# Navigate to directory
cd build_x64

# Build the root project
cmake ../ -G "Visual Studio 17 2022" -A "x64"

# After the project files are built, you can build the project via
cmake --build . --target ALL_BUILD
```

LinaVG library has only 2 dependencies: FreeType for font loading and GLAD for OpenGL extensions when using OpenGL backend. These dependencies are used via pre-built libraries which are pulled from [Lina Dependencies](https://github.com/inanevin/LinaDependencies) repository upon configuration with CMake. If you are not using CMake and would like to build the 


LinaVG provides a variety of configuration variables to tweak the rendering logic. All these can be found under the **Configuration** struct in **Core/Common.hpp** file. Some of them are crucially important such as Display Config or Framebuffer Scale and this document goes over a few of those.

## Display Config

LinaVG uses the current display size for Viewport and Scissor operations, so your application needs to set them before initializing LinaVG. Also, whenever your application's display properties change, you should update these variables.

```cpp

/// <summary>
/// Set this to your application's display pos X (viewport pos).
/// </summary>
unsigned int displayPosX = 0;

/// <summary>
/// Set this to your application's display pos Y (viewport pos).
/// </summary>
unsigned int displayPosY = 0;

/// <summary>
/// Set this to your application's display width.
/// </summary>
unsigned int displayWidth = 0;

/// <summary>
/// Set this to your application's display height.
/// </summary>
unsigned int displayHeight = 0;

```

Similarly, current frame buffer scale is used to multiply the size of internal shapes, such as AA thickness, extruded lines etc. This scale factor corresponds to operating system's scaling factor on e.g. high-dpi screens.

```cpp

/// <summary>
/// Set this to your application's framebuffer scale, e.g. OS scaling factor for high-dpi screens.
/// </summary>
float globalFramebufferScale = 1.0f;

```

You should update this variable whenever your frame buffer scale changes, most window management APIs, like GLFW, provide callbacks to receive this info.
Also, all styling options have their own local version of `framebufferScale`, in case you are drawing multiple windows on multiple monitors.

## Texture UV

You can flip the Y UV of the rendered textures by using:

```cpp

/// <summary>
/// Flips the Y coordinate of texture UVs.
/// </summary>
bool flipTextureUVs = false;

```

## Toggle AA

You can toggle anti-aliasing and set AA width by using:

```cpp

/// <summary>
/// Enable-disable anti-aliasing.
/// </summary>
bool enableAA = true;

/// <summary>
/// Size multiplier for AA vertices.
/// </summary>
float globalAAMultiplier = 1.0f;

```

Also, all styling options have their own local version of `aaMultiplier`, in case you are drawing multiple windows on multiple monitors.

## Unicode Fonts

Normally unicode encoding for iterating chars in a given text is disabled. If your loaded font has non-ASCII characters, enable unicode encoding to support them. More information regarding this is given in LoadFont method.

```cpp

/// <summary>
/// If true, texts will be drawn by interpreting each character w/ 32 bit encoding.
/// Set this to true if you want to draw unicode characters.
/// Also you need to load the glyph ranges using customRanges in LoadFont.
/// Do not forget to send your text with in utf8-format, e.g. c++11 > u8"my string"
/// </summary>
bool useUnicodeEncoding = false;

```

## Logging

LinaVG uses two callback functions (std::function) to pass information about internal errors and info logs. Set these to your custom functions or lambdas to receive them.


```cpp

/// <summary>
/// Set this to your own function to receive error callbacks from LinaVG.
/// </summary>
std::function<void(const LINAVG_STRING&)> errorCallback;

/// <summary>
/// Set this to your own function to receive log callbacks from LinaVG.
/// </summary>
std::function<void(const LINAVG_STRING&)> logCallback;

```

## Debugging

You can use various debug configs to change rendering functionality or get info about draw calls, triangle count etc.

```cpp

/// <summary>
/// For debugging purposes, sets to draw polygon/wireframe mode.
/// </summary>
bool debugWireframeEnabled = false;

```

Look for variables starting with `debug`.

## Standard Library Functionality

LinaVG uses some standard library functions for internal logic. All these functions are exposed to custom macros which you can define in order to use your own structures instead of std namespace. Defining them will only work if you are building LinaVG along with your application. Use these macros before including "LinaVG.hpp" to override them.

Some small functionality, such as error/log callbacks use `std::function` and are not exposed. Also, utf8-encoding for non-ASCII unicode strings use `std::wstring_convert` and `std::u32string`.

```cpp
#define LINAVG_STRING MyOwnStringClass
```

Your own string class needs to support:
* assignment and append (+) operators
* c_str() function to return const char*
* compare() function that returns 0 if comparison checks, 1 if not.

```cpp
#define LINAVG_MAP MyUnorderedMap
```

Your own map class needs to support:
* [] access by key
* const & non-const iterators

```cpp
#define LINAVG_MEMCPY MyOwnMemCpyFunction
```

Needs to be same signature as `std::memcpy`

```cpp
#define LINAVG_MEMMOVE MyOwnMemMoveFunction
```

Needs to be same signature as `std::memmove`

```cpp
#define LINAVG_MALLOC MyOwnMallocFunction
```

Needs to be same signature as `std::malloc`

```cpp
#define LINAVG_FREE MyOwnFreeFunction
```

Needs to be same signature as `std::free`
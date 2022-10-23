LinaVG is distributed with two versions at the moment, GLBackend and NoBackend. NoBackend requires you to register your custom backend in your own application using LinaVG.

### Default GL Backend

The default OpenGL backend modifies certain GL states before rendering, then restores them to the previous state. So ideally it shouldn't affect your application. Please note that LinaVG does not clear any framebuffer, so if you are using multiple frame buffers make sure that you clear your buffers accordingly before calling LinaVG::StartFrame().

Below are the modified OpenGL states, which are restored back after drawing:

```cpp
glDepthMask(GL_FALSE);
glEnable(GL_BLEND);
glBlendEquation(GL_FUNC_ADD);
glBlendFuncSeparate(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA, GL_ONE, GL_ONE_MINUS_SRC_ALPHA);
glDisable(GL_CULL_FACE);
glDisable(GL_DEPTH_TEST);
glDisable(GL_STENCIL_TEST);
glEnable(GL_SCISSOR_TEST);
```

This also allows you to draw the LinaVG on to a separate frame buffer if your application desires. It is also very important to note that even though OpenGL backend restores GL states, it doesn't restore VAO or currently bound GL_TEXTURE_2D, specifically, here are the commands after ending a frame:

```cpp
glActiveTexture(GL_TEXTURE0);
glBindTexture(GL_TEXTURE_2D, 0);
glBindBuffer(GL_ARRAY_BUFFER, 0);
glBindBuffer(GL_ELEMENT_ARRAY_BUFFER, 0);
glBindVertexArray(0);
```

So as any other rendering loop will do, make sure you have proper binding/unbinding of your shaders/textures/buffers so that the next frame will correctly draw your own application alongside LinaVG.

# Custom Backends

If you are not using OpenGL, you have to define your own backend. Before doing this, you need to make sure LinaVG does not try to use it's own OpenGL backend.

## If you are linking against LinaVG using pre-built binaries

Just use the version distributed as "NoBackend".

## If you are compiling the LinaVG project yourself to link against

Generate LinaVG project files by setting the CMake option `LINAVG_BACKEND_GL` to OFF. This will make sure LinaVG is compiled without any OpenGL functionality. Open the project, re-compile & get your static binaries. Now you are ready to define your custom backend in your own project.

## If you are compiling LinaVG along with your source code

Make sure you don't include BackendGL.hpp & .cpp files, they are not needed.
Make sure `LINAVG_BACKEND_GL` is **undefined** in Core/Backend.hpp
Simply delete the define or:

```cpp
#undef LINAVG_BACKEND_GL
```

After you get everything compiling successfully without any OpenGL functionality, check out the base backend class in include/Backends/BaseBackend.hpp. You need to create a backend class deriving from BaseBackend, implementing all pure virtuals. When your custom backend is ready, simply use:

```cpp
LinaVG::Backend::BaseBackend::SetBackend(myBackend);
```

method to set your target backend class, BEFORE `LinaVG::Initialize` call.

## More about the backend functions

Your own backend needs to implement the same functions as the example OpenGL backend.

```cpp
// Public API, if you want to implement your own backend
bool          Initialize();
void          Terminate();
void          StartFrame();
void          DrawGradient(GradientDrawBuffer* buf);
void          DrawTextured(TextureDrawBuffer* buf);
void          DrawDefault(DrawBuffer* buf);
void          DrawSimpleText(SimpleTextDrawBuffer* buf);
void          DrawSDFText(SDFTextDrawBuffer* buf);
void          EndFrame();
void          BufferFontTextureAtlas(int width, int height, int offsetX, int offsetY, unsigned char* data);
void          BindFontTexture(BackendHandle texture);
void          SaveAPIState();
void          RestoreAPIState();
BackendHandle CreateFontTexture(int width, int height);
```

The functions are pretty self-explanatory, few crucial points:

### Initialize

Responsible for creating shaders, buffers, buffer objects, basically any kind of rendering setup. Current GL backend uses 1 VAO, VBO and EBO to handle all drawing, with a single vertex shader, and 5 fragment shaders for default, radial gradients, textured, normal texts and sdf texts.

### StartFrame

* Saves the current backend state, such as blend equations, depth mask usage, whether face culling, scissors etc. are enabled or not. 
* Then sets these tests according to drawing needs, which are explained below this document.
* Sets viewport, calculates ortho-projection matrix and binds the default vertex array.

### DrawXXX

Responsible for retrieving the associated buffers, and performing actual draw calls. 

* Set scissors test based on the values in the target buffer.
* Sets the correct shader.
* Sets uniforms.
* Binds buffers and performs draw calls.

### EndFrame

Unbinds any buffers, restores API state by calling RestoreAPIState.

### SaveAPIState

Saves the current state of the graphics backend into a struct.

### RestoresAPIState

Restores the graphics backend state from the said struct.

### CreateFontTexture 

Creates a texture with the given width and height & returns the handle. The texture will be used for font atlas, so care about the min & mag filters.

### BindFontTexture

Sets the current texture handle active on Texture_2D slot.

## BufferFontTextureAtlas

Assumes that a font texture was just created and bound, buffers custom data into this texture by width & height, as well as offsetX and offsetY. Used to buffer individual character glyphs into a font atlas.



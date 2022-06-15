Normally, the distributed LinaVG binaries are built with `LINAVG_BACKEND_GL` definition enabled. Meaning that the system will use OpenGL functionality to draw. The default OpenGL backend modifies certaint GL states before rendering, then restores them to the previous state. So ideally it shouldn't affect your application. Please note that LinaVG does not clear any buffer, so if you are using multiple frame buffers make sure that you clear your buffers accordingly before calling LinaVG::StartFrame().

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

If you are not using OpenGL, you have to define your own backend (at least at the moment of writing this document) and re-compile LinaVG libraries. If you are using CMake & need to re-compile binaries, you first need to disable LINAVG_GL_BACKEND compile option. If you are compiling LinaVG along with your source code, you can skip this step, and make sure `LINAVG_BACKEND_GL` is undefined in Core/Backend.hpp

```cpp
#undef LINAVG_BACKEND_GL
```

Then create new header & source files for your own backend implementation, and include that instead of GL backend in Core/Backend.hpp

```cpp
#pragma once

#ifndef LinaVGBackend_HPP
#define LinaVGBackend_HPP

// Headers here.
#include "Common.hpp"

// Just making sure LINAVG_BACKEND_GL is undefined.
#undef LINAVG_BACKEND_GL

#ifdef LINAVG_BACKEND_GL
#include "Backends/GL/GLBackend.hpp"
#else
#include "MyOwnBackendHeader.hpp" // Here's your own backend.
#endif

// The rest is the same
namespace LinaVG::Internal
{
    class ShaderData
    {
    public:
        BackendHandle                            m_handle = 0;
        LINAVG_MAP<LINAVG_STRING, BackendHandle> m_uniformMap;
    };

    /// <summary>
    /// Rendering data for various backends. If you are implementing your own backend, you can use this, or choose to create your own structs.
    /// This is only used within the backend.
    /// </summary>
    struct BackendData
    {
        BackendHandle m_vbo = 0;
        BackendHandle m_vao = 0;
        BackendHandle m_ebo = 0;
        ShaderData    m_defaultShaderData;
        ShaderData    m_gradientShaderData;
        ShaderData    m_texturedShaderData;
        ShaderData    m_sdfTextShaderData;
        ShaderData    m_simpleTextShaderData;
        float         m_proj[4][4]                = {0};
        char*         m_defaultVtxShader          = nullptr;
        char*         m_defaultFragShader         = nullptr;
        char*         m_roundedGradientFragShader = nullptr;
        char*         m_texturedFragShader        = nullptr;
        char*         m_sdfTextFragShader         = nullptr;
        char*         m_simpleTextFragShader      = nullptr;
        bool          m_skipDraw                  = false;
    };

    extern LINAVG_API BackendData g_backendData;

} // namespace LinaVG::Internal

```

Your own backend needs to implement the same functions as the example OpenGL backend.

```cpp
// Public API, if you want to implement your own backend, it needs to define these exact signatures.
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



LinaVG supports clipping via global configuration values. You can use these:

```cpp
/// <summary>
/// X position of the clip rectangle. 0,0 = Top-left
/// </summary>
BackendHandle m_clipPosX = 0;

/// <summary>
/// Y position of the clip rectangle. 0,0 = Top-left
/// </summary>
BackendHandle m_clipPosY = 0;

/// <summary>
/// Clip rectangle width.
/// </summary>
BackendHandle m_clipSizeX = 0;

/// <summary>
/// Clip rectangle height.
/// </summary>
BackendHandle m_clipSizeY = 0;

```

When you set these to anything rather than 0, LinaVG will perform scissors operations on the rectangle you have defined. Keep in mind that everything is expected in the coordinate system where top-left is (0,0) and bottom-right is (screenWidth, screenHeight).


```cpp
StyleOptions opts;
opts.m_isFilled = true;

const Vec2 min = Vec2(startPos.x - size.x / 2.0f, startPos.y - size.y / 2.0f);
const Vec2 max = Vec2(startPos.x + size.x / 2.0f, startPos.y + size.y / 2.0f);

if (m_clippingEnabled)
{
    Config.m_clipPosX  = static_cast<BackendHandle>(min.x);
    Config.m_clipPosY  = static_cast<BackendHandle>(min.y);
    Config.m_clipSizeX = static_cast<BackendHandle>(size.x);
    Config.m_clipSizeY = static_cast<BackendHandle>(size.y);
}

// Main rect.
opts.m_color = Vec4(0, 0, 0, 1);
LinaVG::DrawRect(min, max, opts, 0.0f, 1);

// Clipped rect.
opts.m_color = Vec4(0.8f, 0.1f, 0.2f, 1.0f);
LinaVG::DrawRect(Vec2(min.x - 100, min.y - 100), Vec2(min.x + 100, min.y + 100), opts, 0.0f, 2);

// Clipped circle.
LinaVG::DrawCircle(max, 75, opts, 36, 0.0f, 0.0f, 360.0f, 2);

TextOptions textOpts;
textOpts.m_font = m_defaultFont;
LinaVG::DrawTextNormal("This text is clipped by the black rectangle.", Vec2(min.x - 50, min.y + 250), textOpts, 0.0f, 2);

Config.m_clipPosX  = 0;
Config.m_clipPosY  = 0;
Config.m_clipSizeX = 0;
Config.m_clipSizeY = 0;
```

![image](https://user-images.githubusercontent.com/3519379/173237763-6676be83-4851-4053-b1a7-a8980d89fdd2.png)

Here's the same drawing function without clipping:

![image](https://user-images.githubusercontent.com/3519379/173237781-d785ac5e-9d89-4731-961f-d5f8e9638445.png)

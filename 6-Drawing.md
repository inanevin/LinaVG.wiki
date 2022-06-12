So far you should be acquainted with variety of how LinaVG works in regards to configurations, styling and coordinate systems. This section will explain different shape drawing functions. Also, all these functions are well explained in detail in the source code.

## Utility parameters

Almost all drawing functions include two utility parameters outside of styling, which are `rotateAngle` and `drawOrder`. These parameters will be explained here, and then omitted in the function examples below to avoid repetition.

### Rotate Angle

All the vertices of the drawn shape, including any outline and AA vertices, will be rotated by this angle in a final pass. The angle should be supplied in degrees, and internally is spanned between `0.0f-360.0f.` So you can supply any number, there are no limits.

```cpp
### Rotate Angle
defaultStyle.m_color    = LinaVG::Utility::HexToVec4(0x06A77D);
defaultStyle.m_rounding = 0.5f;
// 45 degrees of angle
LinaVG::DrawRect(startPos, Vec2(startPos.x + 150, startPos.y + 150), defaultStyle, 45.0f, 1);
```

![image](https://user-images.githubusercontent.com/3519379/173224380-938d0abb-76e7-401d-a52d-e6b0bb7079cb.png)

### Draw Order

The last parameter for all the drawing calls is `drawOrder`, which will help you achieve z-sorting. Higher draw orders are drawn on top. Draw order is explained in it's own respective section as it requires more details in regards to how it interacts with different draw buffers, e.g. shape buffer or an AA buffer.

## Rectangles

Use DrawRect function to draw a rectangle between two coordinates, `min` and `max`, which correspond to top-left and bottom-right corners of the rectangle respectively.
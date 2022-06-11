One of the most crucial structures in LinaVG is `StyleOptions`. Almost all drawing functionality accepts a parameter for defining the styling of the target shape, and `StyleOptions` struct hold all the data necessary. The struct itself and variables are well documented in the source code, and this document goes over a few of the most crucial options.

## Fill

You can simply set a boolean to determine whether the shape will be drawn as filled or not.

```cpp

// Setup style.
StyleOptions style;
style.m_isFilled = true;
// DrawSomething(...)

```

Applies to all shapes.

![image](https://user-images.githubusercontent.com/3519379/173206133-dca101e5-bec3-492d-a94d-fe5e9b1b557b.png)

## Colors

The m_color variable in StyleOptions is a struct containing a start and an end color, along with gradient parameters. You can also assign a single Vec4 to it for flat shading.

```cpp
// Setup style.
StyleOptions style;

// Next shape will be drawn as flat-red.
style.m_color = Vec4(1, 0, 0, 1);
// DrawSomething(...)

// Next shape will be drawn as red-to-blue horizontal gradient.
style.m_color.m_start = Vec4(1, 0, 0, 1);
style.m_color.m_end   = Vec4(0, 0, 1, 1);
// DrawSomething(...)

// Next shape will be drawn as vertical gradient
style.m_color.m_gradientType = GradientType::Vertical;
// DrawSomething(...)

// Now radial gradient
style.m_color.m_gradientType = GradientType::Radial;
style.m_color.m_radialSize = 1.2f;
// DrawSomething(...)

```

The coloring option affects all shapes and lines. Outlines have their own coloring option, and coloring is not used if the style options define a texture handle.

![image](https://user-images.githubusercontent.com/3519379/173206173-db66296a-6d63-4477-b4c1-b8de85109cde.png)

## Rounding

You can round the corners of all shapes using the rounding option.

```cpp
// Setup style.
StyleOptions style;
style.m_rounding = 0.3f;
// DrawSomething(...)
```

![image](https://user-images.githubusercontent.com/3519379/173206329-5cf5ccfd-2e94-4919-b0b8-da77724850bf.png)

Rounding applies to rectangles, triangles and user-defined-convex shapes.
Same rounding is also used while drawing line-caps and rounded line-joints.

You can also use another variable to only round some of the corners:

```cpp
// Setup style.
StyleOptions style;
style.m_rounding = 0.3f;
style.m_onlyRoundTheseCorners.push_back(0);
style.m_onlyRoundTheseCorners.push_back(3);
// DrawSomething(...)
style.m_onlyRoundTheseCorners.clear();
```

![image](https://user-images.githubusercontent.com/3519379/173206398-3e940697-d1b0-47de-9ab1-0a0bb6c38530.png)


This applies to rectangles, triangles and user-defined-convex shapes. The corners to round must be given as a clock-wise order, e.g. in the above example we rounded the first and last corner using top-left as a starting point and by going clock-wise, thus indices 0 and 3.
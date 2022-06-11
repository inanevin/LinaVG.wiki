Welcome to the LinaVG wiki!

LinaVG is a vector-graphics library which can be used both for retained and immediate-mode GUI purposes. It provides functionality to draw antia-aliased filled and non-filled convex shapes, lines, curves and text rendering (traditional & SDF), with rich styling options such as outlines, drop-shadows, gradients, texturing and more. 

LinaVG is built around a performance-mindset, trying the find the right balance between optimal optimization & rich feature set. It offers an extensive amount of configuration variables for you to tweak the library to your needs for best performance. 

LinaVG repository consist of the LinaVG project itself along with an example C++ desktop application, using GLFW for window creation. You can download a statically build library & headers from the releases to link to your application, or download the source code right away from Github and build it along with your application.

LinaVG uses a few std structures, such as string, memcpy, memmove and so on, but there are macros to override them with your custom replacements for those. You can use these macros if you decide to build LinaVG along with your application, and documentation regarding them is in the following chapters.
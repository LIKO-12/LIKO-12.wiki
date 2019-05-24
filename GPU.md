The GPU peripheral will have those features:
- Creates an application windows which we could draw to.
- Supports low resolutions like 192x128
- Has a frame-buffer which could be accessed in multiple ways, by taking a screenshot (imagedata) or by accessing it in binary format through the RAM peripheral
- Has 16 colors support, which could be changed while operating.
- Supports the creation of `image` and `imagedata` objects.
- Could draw basic shapes, filled or only an outline: point, line, rectangle, triangle, circle, ellipse, polygon.
- Provides mouse input, with the ability to set the mouse cursor image, which doesn't get drawn in the framebuffer.
- Supports drawing transformations, including: translation, scaling, rotating and shearing.
- Supports the creation of `font` and `fontdata` objects, and the ability to draw text at a specific position of the screen.
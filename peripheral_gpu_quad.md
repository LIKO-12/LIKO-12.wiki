# GPU - quad

Quad, a region from an image, used when drawing an image to only draw that section.

## Methods:

### quad:getTextureDimensions

Gets reference image dimensions initially specified in GPU.quad().

```lua
sw, sh = quad:getTextureDimensions()
```

#### Returns:

- **sw (number):** The image width used by the quad.
- **sh (number):** The image height used by the quad.

---

### quad:getViewport

Gets the current viewport of this quad.

```lua
x, y, w, h = quad:getViewport()
```

#### Returns:

- **x (number):** The x coord of the quad's top-left corner.
- **y (number):** The y coord of the quad's top-left corner.
- **w (number):** The width of the quad.
- **h (number):** The height of the quad.

---

### quad:setViewport

Sets the viewport of the quad.

```lua
quad:setViewport(x, y, w, h)
```

#### Arguments:

- **x (number):** The x coord of the quad's top-left corner.
- **y (number):** The y coord of the quad's top-left corner.
- **w (number):** The width of the quad.
- **h (number):** The height of the quad.

---

### quad:type

Gets the type of the object as a string.

```lua
type = quad:type()
```

#### Returns:

- **type (string):** The object type, (Quad).

---

### quad:typeOf

Checks whether an object is of a certain type. If the object has the type with the specified name in its hierarchy, this function will return true.

> For GPUQuad, it returns true for the folowing types: 'Object', 'Quad'

```lua
bool = quad:typeOf(type)
```

#### Arguments:

- **type (string):** The name of the type to check for.

#### Returns:

- **bool (boolean):** True if the object is of the specified type, false otherwise.

---

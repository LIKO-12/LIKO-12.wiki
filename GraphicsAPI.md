# Interface: GraphicsAPI

For drawing shapes on the screen.

## Hierarchy

- [`ShapesAPI`](../wiki/ShapesAPI)

- [`EffectsAPI`](../wiki/EffectsAPI)

- [`ImagesAPI`](../wiki/ImagesAPI)

  ↳ **`GraphicsAPI`**

## Table of contents

### Methods

- [circle](../wiki/GraphicsAPI#circle)
- [clear](../wiki/GraphicsAPI#clear)
- [color](../wiki/GraphicsAPI#color)
- [ellipse](../wiki/GraphicsAPI#ellipse)
- [importImageData](../wiki/GraphicsAPI#importimagedata)
- [isImageData](../wiki/GraphicsAPI#isimagedata)
- [line](../wiki/GraphicsAPI#line)
- [lines](../wiki/GraphicsAPI#lines)
- [makeColorOpaque](../wiki/GraphicsAPI#makecoloropaque)
- [makeColorTransparent](../wiki/GraphicsAPI#makecolortransparent)
- [newImageData](../wiki/GraphicsAPI#newimagedata)
- [point](../wiki/GraphicsAPI#point)
- [points](../wiki/GraphicsAPI#points)
- [polygon](../wiki/GraphicsAPI#polygon)
- [rectangle](../wiki/GraphicsAPI#rectangle)
- [remapColor](../wiki/GraphicsAPI#remapcolor)
- [triangle](../wiki/GraphicsAPI#triangle)

## Methods

### circle

▸ **circle**(`this`, `centerX`, `centerY`, `radius`, `filled?`, `color?`): `void`

Draw a circle on the screen.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | `void` | - |
| `centerX` | `number` | - |
| `centerY` | `number` | - |
| `radius` | `number` | - |
| `filled?` | `boolean` | Whether to fill or only outline. Defaults to false (outline). |
| `color?` | `number` | The color to use. Defaults to the active color. |

#### Returns

`void`

#### Inherited from

[ShapesAPI](../wiki/ShapesAPI).[circle](../wiki/ShapesAPI#circle)

#### Defined in

[packages/game-types/src/modules/graphics/shapes-api.ts:83](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/shapes-api.ts#L83)

___

### clear

▸ **clear**(`this`, `color?`): `void`

Clear the screen and fill it with a specific color.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | `void` | - |
| `color?` | `number` | The color to use. Defaults to the active color. |

#### Returns

`void`

#### Inherited from

[ShapesAPI](../wiki/ShapesAPI).[clear](../wiki/ShapesAPI#clear)

#### Defined in

[packages/game-types/src/modules/graphics/shapes-api.ts:18](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/shapes-api.ts#L18)

___

### color

▸ **color**(`this`, `color?`): `number`

Get and/or set the active color.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | `void` | - |
| `color?` | `number` | The new color to set. |

#### Returns

`number`

The currently active / newly set color.

#### Inherited from

[ShapesAPI](../wiki/ShapesAPI).[color](../wiki/ShapesAPI#color)

#### Defined in

[packages/game-types/src/modules/graphics/shapes-api.ts:11](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/shapes-api.ts#L11)

___

### ellipse

▸ **ellipse**(`this`, `centerX`, `centerY`, `radiusX`, `radiusY`, `filled?`, `color?`): `void`

Draw an ellipse on the screen.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | `void` | - |
| `centerX` | `number` | - |
| `centerY` | `number` | - |
| `radiusX` | `number` | - |
| `radiusY` | `number` | - |
| `filled?` | `boolean` | Whether to fill or only outline. Defaults to false (outline). |
| `color?` | `number` | The color to use. Defaults to the active color. |

#### Returns

`void`

#### Inherited from

[ShapesAPI](../wiki/ShapesAPI).[ellipse](../wiki/ShapesAPI#ellipse)

#### Defined in

[packages/game-types/src/modules/graphics/shapes-api.ts:91](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/shapes-api.ts#L91)

___

### importImageData

▸ **importImageData**(`this`, `data`): [`ImageData`](../wiki/Interfaces.ImageData)

Create an ImageData from a PNG image.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | `void` | - |
| `data` | `string` | The binary representation of the PNG image to import. |

#### Returns

[`ImageData`](../wiki/Interfaces.ImageData)

#### Inherited from

[ImagesAPI](../wiki/ImagesAPI).[importImageData](../wiki/ImagesAPI#importimagedata)

#### Defined in

[packages/game-types/src/modules/graphics/images-api.ts:14](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/images-api.ts#L14)

___

### isImageData

▸ **isImageData**(`this`, `value`): value is ImageData

Checks a value if it's an ImageData or not.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | `void` | - |
| `value` | `unknown` | The value to check. |

#### Returns

value is ImageData

#### Inherited from

[ImagesAPI](../wiki/ImagesAPI).[isImageData](../wiki/ImagesAPI#isimagedata)

#### Defined in

[packages/game-types/src/modules/graphics/images-api.ts:20](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/images-api.ts#L20)

___

### line

▸ **line**(`this`, `x1`, `y1`, `x2`, `y2`, `color?`): `void`

Draw a line on the screen.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | `void` | - |
| `x1` | `number` | - |
| `y1` | `number` | - |
| `x2` | `number` | - |
| `y2` | `number` | - |
| `color?` | `number` | The color to use. Defaults to the active color. |

#### Returns

`void`

#### Inherited from

[ShapesAPI](../wiki/ShapesAPI).[line](../wiki/ShapesAPI#line)

#### Defined in

[packages/game-types/src/modules/graphics/shapes-api.ts:42](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/shapes-api.ts#L42)

___

### lines

▸ **lines**(`this`, `coords`, `color?`): `void`

Draw multiple lines on the screen.

**`Example`**

```ts
lines([16,16, 32,16, 16,32, 32,32], 7);
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | `void` | - |
| `coords` | `number`[] | The coordinates of the line vertices, **must contain an even number of elements.** |
| `color?` | `number` | The color to use. Defaults to the active color. |

#### Returns

`void`

#### Inherited from

[ShapesAPI](../wiki/ShapesAPI).[lines](../wiki/ShapesAPI#lines)

#### Defined in

[packages/game-types/src/modules/graphics/shapes-api.ts:52](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/shapes-api.ts#L52)

___

### makeColorOpaque

▸ **makeColorOpaque**(`this`, `color?`): `void`

Make a specific color opaque (visible) when drawing an image.

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `void` |
| `color?` | `number` |

#### Returns

`void`

#### Inherited from

[EffectsAPI](../wiki/EffectsAPI).[makeColorOpaque](../wiki/EffectsAPI#makecoloropaque)

#### Defined in

[packages/game-types/src/modules/graphics/effects-api.ts:29](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/effects-api.ts#L29)

___

### makeColorTransparent

▸ **makeColorTransparent**(`this`, `color?`): `void`

Make a specific color transparent (invisible) when drawing an image.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | `void` | - |
| `color?` | `number` | The target. Defaults to the active color. |

#### Returns

`void`

#### Inherited from

[EffectsAPI](../wiki/EffectsAPI).[makeColorTransparent](../wiki/EffectsAPI#makecolortransparent)

#### Defined in

[packages/game-types/src/modules/graphics/effects-api.ts:22](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/effects-api.ts#L22)

___

### newImageData

▸ **newImageData**(`this`, `width`, `height`): [`ImageData`](../wiki/Interfaces.ImageData)

Create a new ImageData with specific dimensions, and zero-fill it.

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `void` |
| `width` | `number` |
| `height` | `number` |

#### Returns

[`ImageData`](../wiki/Interfaces.ImageData)

#### Inherited from

[ImagesAPI](../wiki/ImagesAPI).[newImageData](../wiki/ImagesAPI#newimagedata)

#### Defined in

[packages/game-types/src/modules/graphics/images-api.ts:8](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/images-api.ts#L8)

___

### point

▸ **point**(`this`, `x`, `y`, `color?`): `void`

Draw a point on the screen.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | `void` | - |
| `x` | `number` | - |
| `y` | `number` | - |
| `color?` | `number` | The color to use. Defaults to the active color. |

#### Returns

`void`

#### Inherited from

[ShapesAPI](../wiki/ShapesAPI).[point](../wiki/ShapesAPI#point)

#### Defined in

[packages/game-types/src/modules/graphics/shapes-api.ts:25](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/shapes-api.ts#L25)

___

### points

▸ **points**(`this`, `coords`, `color?`): `void`

Draw multiple points on the screen.

**`Example`**

```ts
points([16,16, 32,16, 16,32, 32,32], 7);
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | `void` | - |
| `coords` | `number`[] | The coordinates of the points, **must contain an even number of elements.** |
| `color?` | `number` | The color to use. Defaults to the active color. |

#### Returns

`void`

#### Inherited from

[ShapesAPI](../wiki/ShapesAPI).[points](../wiki/ShapesAPI#points)

#### Defined in

[packages/game-types/src/modules/graphics/shapes-api.ts:35](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/shapes-api.ts#L35)

___

### polygon

▸ **polygon**(`this`, `vertices`, `filled?`, `color?`): `void`

Draw a polygon on the screen.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | `void` | - |
| `vertices` | `number`[] | - |
| `filled?` | `boolean` | Whether to fill or only outline. Defaults to false (outline). |
| `color?` | `number` | The color to use. Defaults to the active color. |

#### Returns

`void`

#### Inherited from

[ShapesAPI](../wiki/ShapesAPI).[polygon](../wiki/ShapesAPI#polygon)

#### Defined in

[packages/game-types/src/modules/graphics/shapes-api.ts:75](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/shapes-api.ts#L75)

___

### rectangle

▸ **rectangle**(`this`, `x`, `y`, `width`, `height`, `filled?`, `color?`): `void`

Draw a rectangle on the screen.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | `void` | - |
| `x` | `number` | - |
| `y` | `number` | - |
| `width` | `number` | - |
| `height` | `number` | - |
| `filled?` | `boolean` | Whether to fill or only outline. Defaults to false (outline). |
| `color?` | `number` | The color to use. Defaults to the active color. |

#### Returns

`void`

#### Inherited from

[ShapesAPI](../wiki/ShapesAPI).[rectangle](../wiki/ShapesAPI#rectangle)

#### Defined in

[packages/game-types/src/modules/graphics/shapes-api.ts:68](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/shapes-api.ts#L68)

___

### remapColor

▸ **remapColor**(`this`, `from`, `to`): `void`

Remaps a color on all drawing operations.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | `void` | - |
| `from` | `number` | The color to replace. |
| `to` | `number` | The color which will replace `from`. |

#### Returns

`void`

#### Inherited from

[EffectsAPI](../wiki/EffectsAPI).[remapColor](../wiki/EffectsAPI#remapcolor)

#### Defined in

[packages/game-types/src/modules/graphics/effects-api.ts:15](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/effects-api.ts#L15)

___

### triangle

▸ **triangle**(`this`, `x1`, `y1`, `x2`, `y2`, `x3`, `y3`, `filled?`, `color?`): `void`

Draw a triangle on the screen.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | `void` | - |
| `x1` | `number` | - |
| `y1` | `number` | - |
| `x2` | `number` | - |
| `y2` | `number` | - |
| `x3` | `number` | - |
| `y3` | `number` | - |
| `filled?` | `boolean` | Whether to fill or only outline. Defaults to false (outline). |
| `color?` | `number` | The color to use. Defaults to the active color. |

#### Returns

`void`

#### Inherited from

[ShapesAPI](../wiki/ShapesAPI).[triangle](../wiki/ShapesAPI#triangle)

#### Defined in

[packages/game-types/src/modules/graphics/shapes-api.ts:60](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/shapes-api.ts#L60)

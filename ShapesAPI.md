# Interface: ShapesAPI

For drawing shapes on the screen.

## Hierarchy

- **`ShapesAPI`**

  ↳ [`GraphicsAPI`](../wiki/GraphicsAPI)

## Table of contents

### Methods

- [circle](../wiki/ShapesAPI#circle)
- [clear](../wiki/ShapesAPI#clear)
- [color](../wiki/ShapesAPI#color)
- [ellipse](../wiki/ShapesAPI#ellipse)
- [line](../wiki/ShapesAPI#line)
- [lines](../wiki/ShapesAPI#lines)
- [point](../wiki/ShapesAPI#point)
- [points](../wiki/ShapesAPI#points)
- [polygon](../wiki/ShapesAPI#polygon)
- [rectangle](../wiki/ShapesAPI#rectangle)
- [triangle](../wiki/ShapesAPI#triangle)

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

#### Defined in

[packages/game-types/src/modules/graphics/shapes-api.ts:91](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/shapes-api.ts#L91)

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

#### Defined in

[packages/game-types/src/modules/graphics/shapes-api.ts:52](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/shapes-api.ts#L52)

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

#### Defined in

[packages/game-types/src/modules/graphics/shapes-api.ts:68](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/shapes-api.ts#L68)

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

#### Defined in

[packages/game-types/src/modules/graphics/shapes-api.ts:60](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/shapes-api.ts#L60)

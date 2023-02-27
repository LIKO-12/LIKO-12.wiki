# Interface: ImageData

[Interfaces](../wiki/Interfaces).ImageData

## Table of contents

### Methods

- [export](../wiki/Interfaces.ImageData#export)
- [getHeight](../wiki/Interfaces.ImageData#getheight)
- [getPixel](../wiki/Interfaces.ImageData#getpixel)
- [getWidth](../wiki/Interfaces.ImageData#getwidth)
- [mapPixels](../wiki/Interfaces.ImageData#mappixels)
- [paste](../wiki/Interfaces.ImageData#paste)
- [setPixel](../wiki/Interfaces.ImageData#setpixel)
- [toImage](../wiki/Interfaces.ImageData#toimage)

## Methods

### export

▸ **export**(`this`): `string`

Encodes the imageData into a PNG image, using the current active colorPalette.

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`ImageData`](../wiki/Interfaces.ImageData) |

#### Returns

`string`

The encoded PNG binary data as a bytes array.

#### Defined in

[packages/game-types/src/modules/graphics/image-data.ts:74](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/image-data.ts#L74)

___

### getHeight

▸ **getHeight**(`this`): `number`

Gets the height of the imageData.

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`ImageData`](../wiki/Interfaces.ImageData) |

#### Returns

`number`

The height of the image in pixels.

#### Defined in

[packages/game-types/src/modules/graphics/image-data.ts:18](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/image-data.ts#L18)

___

### getPixel

▸ **getPixel**(`this`, `x`, `y`): `number`

Gets the color of a pixel in the imageData.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`ImageData`](../wiki/Interfaces.ImageData) | - |
| `x` | `number` | The X coordinates of the pixel. |
| `y` | `number` | The Y coordinates of the pixel. |

#### Returns

`number`

The color of the pixel.

#### Defined in

[packages/game-types/src/modules/graphics/image-data.ts:27](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/image-data.ts#L27)

___

### getWidth

▸ **getWidth**(`this`): `number`

Gets the width of the imageData.

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`ImageData`](../wiki/Interfaces.ImageData) |

#### Returns

`number`

The width of the image in pixels.

#### Defined in

[packages/game-types/src/modules/graphics/image-data.ts:11](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/image-data.ts#L11)

___

### mapPixels

▸ **mapPixels**(`this`, `mapper`): [`ImageData`](../wiki/Interfaces.ImageData)

Applies a `PixelFunction` on all the pixels of the imageData.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`ImageData`](../wiki/Interfaces.ImageData) | - |
| `mapper` | [`PixelFunction`](../wiki/Interfaces#pixelfunction) | The `PixelFunction` to apply on all the pixels. |

#### Returns

[`ImageData`](../wiki/Interfaces.ImageData)

#### Defined in

[packages/game-types/src/modules/graphics/image-data.ts:43](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/image-data.ts#L43)

___

### paste

▸ **paste**(`this`, `source`, `destX?`, `destY?`, `srcX?`, `srcY?`, `srcWidth?`, `srcHeight?`): [`ImageData`](../wiki/Interfaces.ImageData)

Pastes the content of another imageData into this imageData.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`ImageData`](../wiki/Interfaces.ImageData) | - |
| `source` | [`ImageData`](../wiki/Interfaces.ImageData) | The source imageData, can't be null! |
| `destX?` | `number` | The destination's top-left corner X coordinates to paste the image at. Defaults to 0. |
| `destY?` | `number` | The destination's top-left corner Y coordinates to paste the image at. Defaults to 0. |
| `srcX?` | `number` | The X coordinates of the region to paste from the source imageData. Defaults to 0. |
| `srcY?` | `number` | The Y coordinates of the region to paste from the source imageData. Defaults to 0. |
| `srcWidth?` | `number` | The width of the region to paste from the source imageData in pixels. Defaults to the source imageData's width. |
| `srcHeight?` | `number` | The height of the region to paste from the source imageData in pixels. Defaults to the source imageData's height. |

#### Returns

[`ImageData`](../wiki/Interfaces.ImageData)

#### Defined in

[packages/game-types/src/modules/graphics/image-data.ts:59](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/image-data.ts#L59)

___

### setPixel

▸ **setPixel**(`this`, `x`, `y`, `color`): [`ImageData`](../wiki/Interfaces.ImageData)

Sets the color of a pixel in the imageData.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`ImageData`](../wiki/Interfaces.ImageData) | - |
| `x` | `number` | The X coordinates of the pixel. |
| `y` | `number` | The Y coordinates of the pixel. |
| `color` | `number` | The new color of the pixel. |

#### Returns

[`ImageData`](../wiki/Interfaces.ImageData)

#### Defined in

[packages/game-types/src/modules/graphics/image-data.ts:36](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/image-data.ts#L36)

___

### toImage

▸ **toImage**(`this`): [`Image`](../wiki/Interfaces.Image)

Creates a drawable Image from this ImageData.
The content of the created Image can be updated using `Image.refresh()`.

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`ImageData`](../wiki/Interfaces.ImageData) |

#### Returns

[`Image`](../wiki/Interfaces.Image)

The created drawable Image.

#### Defined in

[packages/game-types/src/modules/graphics/image-data.ts:67](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/image-data.ts#L67)

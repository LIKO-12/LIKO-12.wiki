# Interface: Image

[Interfaces](../wiki/Interfaces).Image

## Table of contents

### Methods

- [draw](../wiki/Interfaces.Image#draw)
- [getHeight](../wiki/Interfaces.Image#getheight)
- [getWidth](../wiki/Interfaces.Image#getwidth)
- [refresh](../wiki/Interfaces.Image#refresh)

## Methods

### draw

▸ **draw**(`this`, `x?`, `y?`, `rotation?`, `scaleX?`, `scaleY?`, `srcX?`, `srcY?`, `srcWidth?`, `srcHeight?`): [`Image`](../wiki/Interfaces.Image)

Draw the image on the screen.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`Image`](../wiki/Interfaces.Image) | - |
| `x?` | `number` | The X coordinates of the top-left image's corner. |
| `y?` | `number` | The Y coordinates of the top-left image's corner. |
| `rotation?` | `number` | The rotation of the image in radians. Defaults to 0. |
| `scaleX?` | `number` | The scale of the image on the X-axis. Defaults to 1. |
| `scaleY?` | `number` | The scale of the image on the Y-axis. Defaults to 1. |
| `srcX?` | `number` | The X coordinates of the region to draw from the image. Defaults to 0. |
| `srcY?` | `number` | The Y coordinates of the region to draw from the image. Defaults to 0. |
| `srcWidth?` | `number` | The width of the region to draw from the image in pixels. Defaults to the image's width. |
| `srcHeight?` | `number` | The height of the region to draw from the image in pixels. Defaults to the image's height. |

#### Returns

[`Image`](../wiki/Interfaces.Image)

#### Defined in

[packages/game-types/src/modules/graphics/image.ts:29](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/image.ts#L29)

___

### getHeight

▸ **getHeight**(`this`): `number`

Gets the height of the image.

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Image`](../wiki/Interfaces.Image) |

#### Returns

`number`

The height of the image in pixels.

#### Defined in

[packages/game-types/src/modules/graphics/image.ts:14](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/image.ts#L14)

___

### getWidth

▸ **getWidth**(`this`): `number`

Gets the width of the image.

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Image`](../wiki/Interfaces.Image) |

#### Returns

`number`

The width of the image in pixels.

#### Defined in

[packages/game-types/src/modules/graphics/image.ts:7](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/image.ts#L7)

___

### refresh

▸ **refresh**(`this`): [`Image`](../wiki/Interfaces.Image)

Updates the image's content from the ImageData used to create the image.

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Image`](../wiki/Interfaces.Image) |

#### Returns

[`Image`](../wiki/Interfaces.Image)

#### Defined in

[packages/game-types/src/modules/graphics/image.ts:34](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/image.ts#L34)

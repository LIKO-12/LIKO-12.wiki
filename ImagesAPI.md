# Interface: ImagesAPI

## Hierarchy

- **`ImagesAPI`**

  ↳ [`GraphicsAPI`](../wiki/GraphicsAPI)

## Table of contents

### Methods

- [importImageData](../wiki/ImagesAPI#importimagedata)
- [isImageData](../wiki/ImagesAPI#isimagedata)
- [newImageData](../wiki/ImagesAPI#newimagedata)

## Methods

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

#### Defined in

[packages/game-types/src/modules/graphics/images-api.ts:20](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/images-api.ts#L20)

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

#### Defined in

[packages/game-types/src/modules/graphics/images-api.ts:8](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/images-api.ts#L8)

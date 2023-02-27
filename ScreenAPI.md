# Interface: ScreenAPI

## Table of contents

### Methods

- [flip](../wiki/ScreenAPI#flip)
- [getHeight](../wiki/ScreenAPI#getheight)
- [getWidth](../wiki/ScreenAPI#getwidth)
- [setPaletteColor](../wiki/ScreenAPI#setpalettecolor)

## Methods

### flip

▸ **flip**(`this`): `void`

Wait until the screen is applied and shown to the user.

Helpful when doing some loading operations.

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `void` |

#### Returns

`void`

#### Defined in

[packages/game-types/src/modules/screen.ts:17](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/screen.ts#L17)

___

### getHeight

▸ **getHeight**(`this`): `number`

Get the height of the screen in pixels.

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `void` |

#### Returns

`number`

#### Defined in

[packages/game-types/src/modules/screen.ts:10](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/screen.ts#L10)

___

### getWidth

▸ **getWidth**(`this`): `number`

Get the width of the screen in pixels.

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `void` |

#### Returns

`number`

#### Defined in

[packages/game-types/src/modules/screen.ts:5](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/screen.ts#L5)

___

### setPaletteColor

▸ **setPaletteColor**(`this`, `color`, `r`, `g`, `b`): `void`

Set the RGB values of a palette color.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | `void` | - |
| `color` | `number` | The palette's color to set. |
| `r` | `number` | The red channel value [0-255] |
| `g` | `number` | The green channel value [0-255]. |
| `b` | `number` | The blue channel value [0-255]. |

#### Returns

`void`

#### Defined in

[packages/game-types/src/modules/screen.ts:30](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/screen.ts#L30)

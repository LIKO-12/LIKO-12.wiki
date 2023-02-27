# Interface: EffectsAPI

For applying some graphics effects.

## Hierarchy

- **`EffectsAPI`**

  ↳ [`GraphicsAPI`](../wiki/GraphicsAPI)

## Table of contents

### Methods

- [makeColorOpaque](../wiki/EffectsAPI#makecoloropaque)
- [makeColorTransparent](../wiki/EffectsAPI#makecolortransparent)
- [remapColor](../wiki/EffectsAPI#remapcolor)

## Methods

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

#### Defined in

[packages/game-types/src/modules/graphics/effects-api.ts:22](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/effects-api.ts#L22)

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

#### Defined in

[packages/game-types/src/modules/graphics/effects-api.ts:15](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/effects-api.ts#L15)

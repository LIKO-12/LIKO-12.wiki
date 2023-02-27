# Interface: KeyboardAPI

## Table of contents

### Methods

- [getKeyFromScancode](../wiki/KeyboardAPI#getkeyfromscancode)
- [getScancodeFromKey](../wiki/KeyboardAPI#getscancodefromkey)
- [hasTextInput](../wiki/KeyboardAPI#hastextinput)
- [isDown](../wiki/KeyboardAPI#isdown)
- [isScancodeDown](../wiki/KeyboardAPI#isscancodedown)
- [setTextInput](../wiki/KeyboardAPI#settextinput)

## Methods

### getKeyFromScancode

▸ **getKeyFromScancode**(`this`, `scancode`): [`KeyConstant`](../wiki/Interfaces#keyconstant)

Get the key corresponding to the given hardware scancode.

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `void` |
| `scancode` | [`Scancode`](../wiki/Interfaces#scancode) |

#### Returns

[`KeyConstant`](../wiki/Interfaces#keyconstant)

`"unknown"` if the scancode doesn't map to a KeyConstant on the current system.

#### Defined in

[packages/game-types/src/modules/keyboard/index.ts:28](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/keyboard/index.ts#L28)

___

### getScancodeFromKey

▸ **getScancodeFromKey**(`this`, `key`): [`Scancode`](../wiki/Interfaces#scancode)

Get the hardware scancode corresponding to the given key.

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `void` |
| `key` | [`KeyConstant`](../wiki/Interfaces#keyconstant) |

#### Returns

[`Scancode`](../wiki/Interfaces#scancode)

`"unknown"` if the given key has no known physical representation on the current system.

#### Defined in

[packages/game-types/src/modules/keyboard/index.ts:22](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/keyboard/index.ts#L22)

___

### hasTextInput

▸ **hasTextInput**(`this`): `boolean`

Get whether text input events are enabled.

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `void` |

#### Returns

`boolean`

#### Defined in

[packages/game-types/src/modules/keyboard/index.ts:16](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/keyboard/index.ts#L16)

___

### isDown

▸ **isDown**(`this`, `...keys`): `boolean`

Checks whether one at least of the provided keys is down (this: void, pressed).

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `void` |
| `...keys` | [`KeyConstant`](../wiki/Interfaces#keyconstant)[] |

#### Returns

`boolean`

#### Defined in

[packages/game-types/src/modules/keyboard/index.ts:33](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/keyboard/index.ts#L33)

___

### isScancodeDown

▸ **isScancodeDown**(`this`, `...scancodes`): `boolean`

Checks whether one at least of the provided scancodes is down (this: void, pressed).

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `void` |
| `...scancodes` | [`Scancode`](../wiki/Interfaces#scancode)[] |

#### Returns

`boolean`

#### Defined in

[packages/game-types/src/modules/keyboard/index.ts:38](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/keyboard/index.ts#L38)

___

### setTextInput

▸ **setTextInput**(`this`, `enable`): `void`

Enable or disable text input events.
It is enabled by default on Windows, Mac, and Linux, and disabled by default on iOS and Android.

It would also show the on-screen keyboard for touch devices.

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `void` |
| `enable` | `boolean` |

#### Returns

`void`

#### Defined in

[packages/game-types/src/modules/keyboard/index.ts:11](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/keyboard/index.ts#L11)

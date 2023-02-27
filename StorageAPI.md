# Interface: StorageAPI

The methods provided by this API can fail and throw errors.

## Table of contents

### Methods

- [createDirectory](../wiki/StorageAPI#createdirectory)
- [getAvailableSpace](../wiki/StorageAPI#getavailablespace)
- [getInfo](../wiki/StorageAPI#getinfo)
- [getTotalSpace](../wiki/StorageAPI#gettotalspace)
- [getUsedSpace](../wiki/StorageAPI#getusedspace)
- [open](../wiki/StorageAPI#open)
- [readDirectory](../wiki/StorageAPI#readdirectory)
- [removeDirectory](../wiki/StorageAPI#removedirectory)
- [removeFile](../wiki/StorageAPI#removefile)

## Methods

### createDirectory

▸ **createDirectory**(`this`, `path`): `void`

Creates a directory and any parent directories needed.

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `void` |
| `path` | `string` |

#### Returns

`void`

#### Defined in

[packages/game-types/src/modules/storage.ts:110](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/storage.ts#L110)

___

### getAvailableSpace

▸ **getAvailableSpace**(`this`): `number`

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `void` |

#### Returns

`number`

Available space in bytes.

#### Defined in

[packages/game-types/src/modules/storage.ts:96](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/storage.ts#L96)

___

### getInfo

▸ **getInfo**(`this`, `path`): [`FileInfo`](../wiki/Interfaces#fileinfo)

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `void` |
| `path` | `string` |

#### Returns

[`FileInfo`](../wiki/Interfaces#fileinfo)

#### Defined in

[packages/game-types/src/modules/storage.ts:103](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/storage.ts#L103)

___

### getTotalSpace

▸ **getTotalSpace**(`this`): `number`

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `void` |

#### Returns

`number`

Total space in bytes.

#### Defined in

[packages/game-types/src/modules/storage.ts:86](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/storage.ts#L86)

___

### getUsedSpace

▸ **getUsedSpace**(`this`): `number`

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `void` |

#### Returns

`number`

Used space in bytes.

#### Defined in

[packages/game-types/src/modules/storage.ts:91](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/storage.ts#L91)

___

### open

▸ **open**(`this`, `path`, `mode?`): [`FileStream`](../wiki/Interfaces.FileStream)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | `void` | - |
| `path` | `string` | - |
| `mode?` | [`FileMode`](../wiki/Interfaces#filemode) | defaults to `'r'`. |

#### Returns

[`FileStream`](../wiki/Interfaces.FileStream)

#### Defined in

[packages/game-types/src/modules/storage.ts:101](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/storage.ts#L101)

___

### readDirectory

▸ **readDirectory**(`this`, `path`): `string`[]

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `void` |
| `path` | `string` |

#### Returns

`string`[]

#### Defined in

[packages/game-types/src/modules/storage.ts:114](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/storage.ts#L114)

___

### removeDirectory

▸ **removeDirectory**(`this`, `path`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `void` |
| `path` | `string` |

#### Returns

`void`

#### Defined in

[packages/game-types/src/modules/storage.ts:112](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/storage.ts#L112)

___

### removeFile

▸ **removeFile**(`this`, `path`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `void` |
| `path` | `string` |

#### Returns

`void`

#### Defined in

[packages/game-types/src/modules/storage.ts:105](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/storage.ts#L105)

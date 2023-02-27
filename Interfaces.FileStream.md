# Interface: FileStream

[Interfaces](../wiki/Interfaces).FileStream

The methods provided by this API can fail and throw errors.

## Table of contents

### Methods

- [close](../wiki/Interfaces.FileStream#close)
- [flush](../wiki/Interfaces.FileStream#flush)
- [read](../wiki/Interfaces.FileStream#read)
- [seek](../wiki/Interfaces.FileStream#seek)
- [setvbuff](../wiki/Interfaces.FileStream#setvbuff)
- [write](../wiki/Interfaces.FileStream#write)

## Methods

### close

▸ **close**(`this`): `void`

Note that files are automatically closed when their handles are garbage collected,
but that takes an unpredictable amount of time to happen.

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`FileStream`](../wiki/Interfaces.FileStream) |

#### Returns

`void`

#### Defined in

[packages/game-types/src/modules/storage.ts:74](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/storage.ts#L74)

___

### flush

▸ **flush**(`this`): `void`

Flushes any buffered written data in the file to the disk.

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`FileStream`](../wiki/Interfaces.FileStream) |

#### Returns

`void`

#### Defined in

[packages/game-types/src/modules/storage.ts:68](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/storage.ts#L68)

___

### read

▸ **read**(`this`, `byteCount?`): `undefined` \| `string`

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`FileStream`](../wiki/Interfaces.FileStream) | - |
| `byteCount?` | `number` | (defaults to all). |

#### Returns

`undefined` \| `string`

The data read or `undefined` when the end is reached.

#### Defined in

[packages/game-types/src/modules/storage.ts:31](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/storage.ts#L31)

___

### seek

▸ **seek**(`this`, `whence?`, `offset?`): `number`

Sets and gets the file position, measured from the beginning of the file,
to the position given by offset plus a base specified by the string whence, as follows:

- `set`: base is position 0 (beginning of the file).
- `cur`: base is current position.
- `end`: base is end of file.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `this` | [`FileStream`](../wiki/Interfaces.FileStream) | - |
| `whence?` | ``"end"`` \| ``"set"`` \| ``"cur"`` | defaults to `'cur'`. |
| `offset?` | `number` | defaults to `0`. |

#### Returns

`number`

Position (relative to the start) after seeking.

#### Defined in

[packages/game-types/src/modules/storage.ts:50](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/storage.ts#L50)

___

### setvbuff

▸ **setvbuff**(`this`, `mode`, `size?`): `void`

Sets the buffering mode for an output file. There are three available modes:

- `no`: no buffering; the result of any output operation appears immediately.
- `full`: full buffering; output operation is performed only when the buffer is full
(or when you explicitly flush the file (see io.flush)).
- `line`: line buffering; output is buffered until a newline is output or there is any input
from some special files (such as a terminal device).

For the last two cases, size specifies the size of the buffer, in bytes. The default is an appropriate size.

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`FileStream`](../wiki/Interfaces.FileStream) |
| `mode` | ``"no"`` \| ``"full"`` \| ``"line"`` |
| `size?` | `number` |

#### Returns

`void`

#### Defined in

[packages/game-types/src/modules/storage.ts:63](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/storage.ts#L63)

___

### write

▸ **write**(`this`, `...values`): [`FileStream`](../wiki/Interfaces.FileStream)

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`FileStream`](../wiki/Interfaces.FileStream) |
| `...values` | (`string` \| `number`)[] |

#### Returns

[`FileStream`](../wiki/Interfaces.FileStream)

the file itself. (allows chained methods calls).

#### Defined in

[packages/game-types/src/modules/storage.ts:36](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/storage.ts#L36)

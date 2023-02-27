# Interface: EventsAPI

## Table of contents

### Methods

- [clear](../wiki/EventsAPI#clear)
- [getCount](../wiki/EventsAPI#getcount)
- [isEmpty](../wiki/EventsAPI#isempty)
- [peek](../wiki/EventsAPI#peek)
- [pull](../wiki/EventsAPI#pull)
- [pullPassively](../wiki/EventsAPI#pullpassively)

## Methods

### clear

▸ **clear**(`this`): `void`

Clear the events queue.

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `void` |

#### Returns

`void`

#### Defined in

[packages/game-types/src/modules/events.ts:27](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/events.ts#L27)

___

### getCount

▸ **getCount**(`this`): `number`

Get the count of the events queued.

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `void` |

#### Returns

`number`

#### Defined in

[packages/game-types/src/modules/events.ts:32](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/events.ts#L32)

___

### isEmpty

▸ **isEmpty**(`this`): `boolean`

Check whether there are no events queued or not.

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `void` |

#### Returns

`boolean`

#### Defined in

[packages/game-types/src/modules/events.ts:37](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/events.ts#L37)

___

### peek

▸ **peek**(`this`): [`LuaMultiReturn`](../wiki/Interfaces#luamultireturn)<`never`[] \| [eventName: string, ...args: any[]]\>

Peek into the upcoming event without remove it from the queue.

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `void` |

#### Returns

[`LuaMultiReturn`](../wiki/Interfaces#luamultireturn)<`never`[] \| [eventName: string, ...args: any[]]\>

`eventName: string | undefined`.

`...args: any[]`.

#### Defined in

[packages/game-types/src/modules/events.ts:22](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/events.ts#L22)

___

### pull

▸ **pull**(`this`): [`LuaMultiReturn`](../wiki/Interfaces#luamultireturn)<[eventName: string, ...args: any[]]\>

Pull an event actively which could suspend the machine until an event is pushed.

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `void` |

#### Returns

[`LuaMultiReturn`](../wiki/Interfaces#luamultireturn)<[eventName: string, ...args: any[]]\>

`eventName: string`.

`...args: any[]`.

#### Defined in

[packages/game-types/src/modules/events.ts:7](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/events.ts#L7)

___

### pullPassively

▸ **pullPassively**(`this`): [`LuaMultiReturn`](../wiki/Interfaces#luamultireturn)<[eventName: string, ...args: any[]] \| `never`[]\>

Pull an event without suspending the machine if there was none.
But instead `undefined` will simply be returned.

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `void` |

#### Returns

[`LuaMultiReturn`](../wiki/Interfaces#luamultireturn)<[eventName: string, ...args: any[]] \| `never`[]\>

`eventName: string | undefined`.

`...args: any[]`.

#### Defined in

[packages/game-types/src/modules/events.ts:15](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/events.ts#L15)

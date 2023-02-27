# Module: Interfaces

## Table of contents

### Interfaces

- [FileStream](../wiki/Interfaces.FileStream)
- [Image](../wiki/Interfaces.Image)
- [ImageData](../wiki/Interfaces.ImageData)

### Type Aliases

- [FileInfo](../wiki/Interfaces#fileinfo)
- [FileMode](../wiki/Interfaces#filemode)
- [KeyConstant](../wiki/Interfaces#keyconstant)
- [LuaMultiReturn](../wiki/Interfaces#luamultireturn)
- [PixelFunction](../wiki/Interfaces#pixelfunction)
- [Scancode](../wiki/Interfaces#scancode)

## Type Aliases

### FileInfo

Ƭ **FileInfo**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `modtime?` | `number` | The file's last modification time in seconds since the unix epoch. |
| `size?` | `number` | The size in bytes of the file. |
| `type` | ``"file"`` \| ``"directory"`` \| ``"symlink"`` \| ``"other"`` | The file type of the object at the path. |

#### Defined in

[packages/game-types/src/modules/storage.ts:6](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/storage.ts#L6)

___

### FileMode

Ƭ **FileMode**: ``"r"`` \| ``"w"`` \| ``"a"`` \| ``"r+"`` \| ``"w+"`` \| ``"a+"``

#### Defined in

[packages/game-types/src/modules/storage.ts:4](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/storage.ts#L4)

___

### KeyConstant

Ƭ **KeyConstant**: ``"a"`` \| ``"b"`` \| ``"c"`` \| ``"d"`` \| ``"e"`` \| ``"f"`` \| ``"g"`` \| ``"h"`` \| ``"i"`` \| ``"j"`` \| ``"k"`` \| ``"l"`` \| ``"m"`` \| ``"n"`` \| ``"o"`` \| ``"p"`` \| ``"q"`` \| ``"r"`` \| ``"s"`` \| ``"t"`` \| ``"u"`` \| ``"v"`` \| ``"w"`` \| ``"x"`` \| ``"y"`` \| ``"z"`` \| ``"0"`` \| ``"1"`` \| ``"2"`` \| ``"3"`` \| ``"4"`` \| ``"5"`` \| ``"6"`` \| ``"7"`` \| ``"8"`` \| ``"9"`` \| ``"space"`` \| ``"!"`` \| ``"\""`` \| ``"#"`` \| ``"$"`` \| ``"&"`` \| ``"'"`` \| ``"("`` \| ``")"`` \| ``"*"`` \| ``"+"`` \| ``","`` \| ``"-"`` \| ``"."`` \| ``"/"`` \| ``":"`` \| ``";"`` \| ``"<"`` \| ``"="`` \| ``">"`` \| ``"?"`` \| ``"@"`` \| ``"["`` \| ``"\\"`` \| ``"]"`` \| ``"^"`` \| ``"_"`` \| ``"`"`` \| ``"kp0"`` \| ``"kp1"`` \| ``"kp2"`` \| ``"kp3"`` \| ``"kp4"`` \| ``"kp5"`` \| ``"kp6"`` \| ``"kp7"`` \| ``"kp8"`` \| ``"kp9"`` \| ``"kp."`` \| ``"kp/"`` \| ``"kp*"`` \| ``"kp-"`` \| ``"kp+"`` \| ``"kpenter"`` \| ``"kp="`` \| ``"up"`` \| ``"down"`` \| ``"right"`` \| ``"left"`` \| ``"home"`` \| ``"end"`` \| ``"pageup"`` \| ``"pagedown"`` \| ``"insert"`` \| ``"backspace"`` \| ``"tab"`` \| ``"clear"`` \| ``"return"`` \| ``"delete"`` \| ``"f1"`` \| ``"f2"`` \| ``"f3"`` \| ``"f4"`` \| ``"f5"`` \| ``"f6"`` \| ``"f7"`` \| ``"f8"`` \| ``"f9"`` \| ``"f10"`` \| ``"f11"`` \| ``"f12"`` \| ``"f13"`` \| ``"f14"`` \| ``"f15"`` \| ``"numlock"`` \| ``"capslock"`` \| ``"scrollock"`` \| ``"rshift"`` \| ``"lshift"`` \| ``"rctrl"`` \| ``"lctrl"`` \| ``"ralt"`` \| ``"lalt"`` \| ``"rmeta"`` \| ``"lmeta"`` \| ``"lsuper"`` \| ``"rsuper"`` \| ``"mode"`` \| ``"compose"`` \| ``"pause"`` \| ``"escape"`` \| ``"help"`` \| ``"print"`` \| ``"sysreq"`` \| ``"break"`` \| ``"menu"`` \| ``"power"`` \| ``"euro"`` \| ``"undo"`` \| ``"www"`` \| ``"mail"`` \| ``"calculator"`` \| ``"appsearch"`` \| ``"apphome"`` \| ``"appback"`` \| ``"appforward"`` \| ``"apprefresh"`` \| ``"appbookmarks"``

All the keys you can press. Note that some keys may not be available on your
keyboard or system.

**`Link`**

[KeyConstant](https://love2d.org/wiki/KeyConstant)

#### Defined in

[packages/game-types/src/modules/keyboard/keys.ts:6](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/keyboard/keys.ts#L6)

___

### LuaMultiReturn

Ƭ **LuaMultiReturn**<`T`\>: `T` & { `__tstlMultiReturn`: `any`  }

Represents multiple return values as a tuple.
For more information see: https://typescripttolua.github.io/docs/advanced/language-extensions

#### Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | extends `any`[] | A tuple type with each element type representing a return value's type. |

#### Defined in

node_modules/@typescript-to-lua/language-extensions/index.d.ts:40

___

### PixelFunction

Ƭ **PixelFunction**: (`this`: `void`, `x`: `number`, `y`: `number`, `color`: `number`) => `number`

#### Type declaration

▸ (`this`, `x`, `y`, `color`): `number`

##### Parameters

| Name | Type |
| :------ | :------ |
| `this` | `void` |
| `x` | `number` |
| `y` | `number` |
| `color` | `number` |

##### Returns

`number`

#### Defined in

[packages/game-types/src/modules/graphics/image-data.ts:3](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/graphics/image-data.ts#L3)

___

### Scancode

Ƭ **Scancode**: ``"a"`` \| ``"b"`` \| ``"c"`` \| ``"d"`` \| ``"e"`` \| ``"f"`` \| ``"g"`` \| ``"h"`` \| ``"i"`` \| ``"j"`` \| ``"k"`` \| ``"l"`` \| ``"m"`` \| ``"n"`` \| ``"o"`` \| ``"p"`` \| ``"q"`` \| ``"r"`` \| ``"s"`` \| ``"t"`` \| ``"u"`` \| ``"v"`` \| ``"w"`` \| ``"x"`` \| ``"y"`` \| ``"z"`` \| ``"1"`` \| ``"2"`` \| ``"3"`` \| ``"4"`` \| ``"5"`` \| ``"6"`` \| ``"7"`` \| ``"8"`` \| ``"9"`` \| ``"0"`` \| ``"return"`` \| ``"escape"`` \| ``"backspace"`` \| ``"tab"`` \| ``"space"`` \| ``"-"`` \| ``"="`` \| ``"["`` \| ``"]"`` \| ``"\\"`` \| ``"nonus#"`` \| ``";"`` \| ``"'"`` \| ``"`"`` \| ``","`` \| ``"."`` \| ``"/"`` \| ``"capslock"`` \| ``"f1"`` \| ``"f2"`` \| ``"f3"`` \| ``"f4"`` \| ``"f5"`` \| ``"f6"`` \| ``"f7"`` \| ``"f8"`` \| ``"f9"`` \| ``"f10"`` \| ``"f11"`` \| ``"f12"`` \| ``"f13"`` \| ``"f14"`` \| ``"f15"`` \| ``"f16"`` \| ``"f17"`` \| ``"f18"`` \| ``"f19"`` \| ``"f20"`` \| ``"f21"`` \| ``"f22"`` \| ``"f23"`` \| ``"f24"`` \| ``"lctrl"`` \| ``"lshift"`` \| ``"lalt"`` \| ``"lgui"`` \| ``"rctrl"`` \| ``"rshift"`` \| ``"ralt"`` \| ``"rgui"`` \| ``"printscreen"`` \| ``"scrolllock"`` \| ``"pause"`` \| ``"insert"`` \| ``"home"`` \| ``"numlock"`` \| ``"pageup"`` \| ``"delete"`` \| ``"end"`` \| ``"pagedown"`` \| ``"right"`` \| ``"left"`` \| ``"down"`` \| ``"up"`` \| ``"nonusbackslash"`` \| ``"application"`` \| ``"execute"`` \| ``"help"`` \| ``"menu"`` \| ``"select"`` \| ``"stop"`` \| ``"again"`` \| ``"undo"`` \| ``"cut"`` \| ``"copy"`` \| ``"paste"`` \| ``"find"`` \| ``"kp/"`` \| ``"kp*"`` \| ``"kp-"`` \| ``"kp+"`` \| ``"kp="`` \| ``"kpenter"`` \| ``"kp1"`` \| ``"kp2"`` \| ``"kp3"`` \| ``"kp4"`` \| ``"kp5"`` \| ``"kp6"`` \| ``"kp7"`` \| ``"kp8"`` \| ``"kp9"`` \| ``"kp0"`` \| ``"kp."`` \| ``"international1"`` \| ``"international2"`` \| ``"international3"`` \| ``"international4"`` \| ``"international5"`` \| ``"international6"`` \| ``"international7"`` \| ``"international8"`` \| ``"international9"`` \| ``"lang1"`` \| ``"lang2"`` \| ``"lang3"`` \| ``"lang4"`` \| ``"lang5"`` \| ``"mute"`` \| ``"volumeup"`` \| ``"volumedown"`` \| ``"audionext"`` \| ``"audioprev"`` \| ``"audiostop"`` \| ``"audioplay"`` \| ``"audiomute"`` \| ``"mediaselect"`` \| ``"www"`` \| ``"mail"`` \| ``"calculator"`` \| ``"computer"`` \| ``"acsearch"`` \| ``"achome"`` \| ``"acback"`` \| ``"acforward"`` \| ``"acstop"`` \| ``"acrefresh"`` \| ``"acbookmarks"`` \| ``"power"`` \| ``"brightnessdown"`` \| ``"brightnessup"`` \| ``"displayswitch"`` \| ``"kbdillumtoggle"`` \| ``"kbdillumdown"`` \| ``"kbdillumup"`` \| ``"eject"`` \| ``"sleep"`` \| ``"alterase"`` \| ``"sysreq"`` \| ``"cancel"`` \| ``"clear"`` \| ``"prior"`` \| ``"return2"`` \| ``"separator"`` \| ``"out"`` \| ``"oper"`` \| ``"clearagain"`` \| ``"crsel"`` \| ``"exsel"`` \| ``"kp00"`` \| ``"kp000"`` \| ``"thsousandsseparator"`` \| ``"decimalseparator"`` \| ``"currencyunit"`` \| ``"currencysubunit"`` \| ``"app1"`` \| ``"app2"`` \| ``"unknown"``

Keyboard scancodes.

Scancodes are keyboard layout-independent, so the scancode "w" will be
generated if the key in the same place as the "w" key on an American QWERTY
keyboard is pressed, no matter what the key is labelled or what the user's
operating system settings are.

Using scancodes, rather than keycodes, is useful because keyboards with layouts
differing from the US/UK layout(s) might have keys that generate 'unknown'
keycodes, but the scancodes will still be detected. This however would
necessitate having a list for each keyboard layout one would choose to support.

One could use textinput or textedited instead, but those only give back the end
result of keys used, i.e. you can't get modifiers on their own from it, only
the final symbols that were generated.

**`Link`**

[Scancode](https://love2d.org/wiki/Scancode)

#### Defined in

[packages/game-types/src/modules/keyboard/scancodes.ts:19](https://github.com/LIKO-12/LIKO-12/blob/384f5b6/packages/game-types/src/modules/keyboard/scancodes.ts#L19)

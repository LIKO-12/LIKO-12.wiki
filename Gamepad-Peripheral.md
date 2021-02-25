# Gamepad - Gamepad

Handles the input of the gamepads.

## Methods:

### Gamepad._CancelMapping

Erases mapping state.

```lua
Gamepad._CancelMapping()
```

---

### Gamepad._GetGUID

Sets mapping state to GUID.

```lua
Gamepad._GetGUID()
```

---

### Gamepad._MapButton

Sets mapping state to MapButton.

```lua
Gamepad._MapButton()
```

---

### Gamepad._SaveMap

Saves mapping to 'Miscellaneous/GamepadMapping.txt'.

```lua
Gamepad._SaveMap()
```

---

## Events:

### `gamepadaxis`

Triggered when the joystick is moved.

```lua
function _gamepadaxis(joystick, axis)
	--Content run when the event is triggered
end
```

#### Arguments:

- **joystick (table):** The joystick that was moved.
- **axis (string):** The axis is was pushed on (leftx or lefty).

---

### `gamepadpressed`

A button on the gamepad was pressed.

```lua
function _gamepadpressed(joystick, button)
	--Content run when the event is triggered
end
```

#### Arguments:

- **joystick (table):** The joystick with the pressed button.
- **button (string):** The name of the pressed button.

---

### `gamepadreleased`

A button on the gamepad was released.

```lua
function _gamepadreleased(joystick, button)
	--Content run when the event is triggered
end
```

#### Arguments:

- **joystick (table):** The joystick with the released button.
- **button (string):** The name of the released button.

---

### `joystickadded`

Triggered when a joystick is connected.

```lua
function _joystickadded(joystick)
	--Content run when the event is triggered
end
```

#### Arguments:

- **joystick (table):** The joystick that was added.

---

### `joystickaxis`

Map the joystick movements.

```lua
function _joystickaxis(joystick, axis, value)
	--Content run when the event is triggered
end
```

#### Arguments:

- **joystick (table):** The joystick to map.
- **axis (number):** The index to map to.
- **value (number):** Value of the axis.

---

### `joystickhat`

Map the 8-direction hat movements.

> direction can be: 'd' (down), 'l' (left), 'r' (right), or 'u' (up)

```lua
function _joystickhat(joystick, hat, direction)
	--Content run when the event is triggered
end
```

#### Arguments:

- **joystick (table):** The joystick to map.
- **hat (number):** The index to map to.
- **direction (string):** Direction to map for.

---

### `joystickpressed`

Map a button on the joysitck.

```lua
function _joystickpressed(joystick, button)
	--Content run when the event is triggered
end
```

#### Arguments:

- **joystick (table):** The joystick with the button.
- **button (string):** The button to map.

---

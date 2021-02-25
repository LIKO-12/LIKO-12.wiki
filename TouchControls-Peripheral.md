# TouchControls - The Touch Gamepad Input

Shows a gamepad like touch controls for mobile users.

## Methods:

### TouchControls.setInput

Turns on or off the touch controls.

```lua
TouchControls.setInput(bool)
```

#### Arguments:

- **bool (boolean):** Wheather the touch controls should be on

---

## Events:

### `touchcontrol`

Triggered when the state of a virtual touch button has changed.

```lua
function _touchcontrol(state, button)
	--Content run when the event is triggered
end
```

#### Arguments:

- **state (boolean):** The state of the button: True when pressed, False when released.
- **button (number):** The ID of the button: (1: Left, 2: Right, 3: Up, 4: Down, 5: A, 6: B, 6: Start).

---

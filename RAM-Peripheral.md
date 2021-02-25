# RAM - Random Access Memory

Allows the creation of video memory effects.

Allows the creation of video memory effects.

## Memory Table:

```
0x0 -> 0x2FFF - The Video RAM
0x3000 -> 0x5FFF - The Label Image
0x6000 -> 0x15FFF - The FDD RAM
```
**Note:** The FDD RAM is used by DiskOS when saving your game into a `.png`

## Methods:

### RAM.memcpy

Copies data in RAM.

Copies data from one location to another in video memory.

```lua
RAM.memcpy(from_address, to_address, length)
```

#### Arguments:

- **from_address (number):** The address of the data to be copied.
- **to_address (number):** The address the data should be copied to.
- **length (number):** Length of the data to copy.

---

### RAM.memget

Gets data from RAM.

Returns a string of data from video memory.

```lua
data = RAM.memget(address, length)
```

#### Arguments:

- **address (number):** The address of the data to read.
- **length (number):** Length of the data to read.

#### Returns:

- **data (string):** Data that was read.

---

### RAM.memset

Sets data to RAM.

Writes a string of data to video memory.

```lua
RAM.memset(address, data)
```

#### Arguments:

- **address (number):** The address of the location to write to.
- **data (string):** Data to write to that location.

---

### RAM.peek

Peeks a byte section in RAM.

Peeks (reads) a byte section in video memory.

```lua
value = RAM.peek(address)
```

#### Arguments:

- **address (number):** An address to the location to read.

#### Returns:

- **value (number):** Value of the byte, that was read.

---

### RAM.peek4

Peeks a half byte section in RAM.

Peeks (reads) a half byte section in video memory.

> The address is for the specific half byte.

```lua
value = RAM.peek4(address)
```

#### Arguments:

- **address (number):** An address to the location to read.

#### Returns:

- **value (number):** Value of the half byte, that was read.

---

### RAM.poke

Pokes a byte section in RAM.

Pokes (writes) to a byte section in video memory.

```lua
RAM.poke(address, value)
```

#### Arguments:

- **address (number):** An address to the location to read.
- **value (number):** Value to write to the byte.

---

### RAM.poke4

Pokes a half byte section in RAM.

Pokes (writes) to a half byte section in video memory.

> The address is for the specific half byte.

```lua
RAM.poke4(address, value)
```

#### Arguments:

- **address (number):** An address to the location to read.
- **value (number):** Value to write to the half byte.

---

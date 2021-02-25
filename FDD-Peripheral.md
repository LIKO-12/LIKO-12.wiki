# FDD - Floppy Disk Drive

This peripheral is responsible for loading and reading data inside of PNGs, invisibly to the user.

## Methods:

### FDD.exportDisk

Exports current floppy disk

```lua
fimg = FDD.exportDisk()
```

#### Returns:

- **fimg (string):** The current floppy disk.

---

### FDD.importDisk

Imports and mounts a floppy disk

```lua
FDD.importDisk(data)
```

#### Arguments:

- **data (string):** Disk to import.

---

### FDD.newDisk

Creates a new floppy disk and mounts it

```lua
FDD.newDisk([tname])
```

#### Arguments:

- **tname (string) (Default: `"Blue"`):** Template name, without the .png extension.

---

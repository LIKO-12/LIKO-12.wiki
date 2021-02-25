# HDD - Hard Disk Drive

This peripheral gives access to LIKO-12's virtual drives.

## Methods:

### HDD.append

Appends content to the end of a file.

```lua
HDD.append(file, text)
```

#### Arguments:

- **file (string):** File to append to.
- **text (string):** Text to append.

---

### HDD.delete

Deletes a file.

```lua
HDD.delete(file)
```

#### Arguments:

- **file (string):** File to delete.

---

### HDD.drive

Changes the current drive.

```lua
HDD.drive(drive)
```

#### Arguments:

- **drive (string):** Drive to change to.

---

### HDD.exists

Returns true if a file or directory exists.

```lua
existent = HDD.exists(file)
```

#### Arguments:

- **file (string):** File to check.

#### Returns:

- **existent (boolean):** Existence of file or directory.

---

### HDD.getDirectoryItems

Returns a table containing items in a directory.

```lua
files = HDD.getDirectoryItems(directory)
```

#### Arguments:

- **directory (string):** Directory to list items of.

#### Returns:

- **files (table):** List of files in the directory.

---

### HDD.getLastModified

Returns the Unix timestamp of a file.

```lua
timestamp = HDD.getLastModified(file)
```

#### Arguments:

- **file (string):** File to get timestamp of.

#### Returns:

- **timestamp (number):** Unix timestamp of the file.

---

### HDD.isDirectory

Returns true if the path given represents a directory.

```lua
isDirectory = HDD.isDirectory(file)
```

#### Arguments:

- **file (string):** File to check if it is a directory.

#### Returns:

- **isDirectory (boolean):** True if it is a directory, false otherwise.

---

### HDD.isFile

Returns true if the path given represents a file.

```lua
isFile = HDD.isFile(file)
```

#### Arguments:

- **file (string):** Checks if it is a file.

#### Returns:

- **isFile (boolean):** True if it is a file, false otherwise.

---

### HDD.load

Loads the contents of a Lua script as a function.

```lua
chunk, ok = HDD.load(file)
```

#### Arguments:

- **file (string):** File to load.

#### Returns:

- **chunk (function, nil):** Loaded file function, nil when fails to load.
- **ok (string, nil):** The error message when failed to load.

---

### HDD.newDirectory

Creates a directory.

```lua
HDD.newDirectory(path)
```

#### Arguments:

- **path (string):** Path to new directory.

---

### HDD.read

Returns the content of a file.

```lua
data = HDD.read(file)
```

#### Arguments:

- **file (string):** File to read.

#### Returns:

- **data (string):** The content of the file.

---

### HDD.size

Gets the size of a file in bytes.

```lua
size = HDD.size(file)
```

#### Arguments:

- **file (string):** File to get size of.

#### Returns:

- **size (number):** The size of the file in bytes.

---

### HDD.write

Writes content to a file (Will override anything in the file).

```lua
HDD.write(file, text)
```

#### Arguments:

- **file (string):** File to write to.
- **text (string):** Text to write.

---

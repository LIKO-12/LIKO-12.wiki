# WEB - WEB

This peripheral gives access into the Internet.

## Methods:

### WEB.hasLuaSec

Checks if it has Luasec.

```lua
hasLuaSec = WEB.hasLuaSec()
```

#### Returns:

- **hasLuaSec (boolean):** True if it has LuaSec, false otherwise.

---

### WEB.luasec

Load a luasec submodule.

```lua
submodule = WEB.luasec(name)
```

#### Arguments:

- **name (string):** Name of submodule to load.

#### Returns:

- **submodule (table):** The loaded submodule.

---

### WEB.luasocket

Load a submodule.

```lua
submodule = WEB.luasocket(name)
```

#### Arguments:

- **name (string):** Name of submodule to load.

#### Returns:

- **submodule (table):** The loaded submodule.

---

### WEB.send

Send a request to a URL.

```lua
requestID = WEB.send(url, [args])
```

#### Arguments:

- **url (string):** URL to send request to.
- **args (table) (Default: `nil`):** Arguements to send in the request.

#### Returns:

- **requestID (number):** The request's id, used to read it later.

---

### WEB.urlEncode

Encode a url to send it.

```lua
url = WEB.urlEncode(url)
```

#### Arguments:

- **url (string):** URL to encode.

#### Returns:

- **url (string):** The encoded URL.

---

## Events:

### `HTTP_Body`

Triggered when a chunk of the HTTP response body is recieved.

```lua
function _HTTP_Body(requestID, chunk)
	--Content run when the event is triggered
end
```

#### Arguments:

- **requestID (number):** The requestID returned by WEB.send().
- **chunk (string):** A chunk (part) of the response body, they're recieved in the correct order.

---

### `HTTP_Failed`

Triggered when a HTTP request fails.

```lua
function _HTTP_Failed(requestID, reason)
	--Content run when the event is triggered
end
```

#### Arguments:

- **requestID (number):** The requestID returned by WEB.send().
- **reason (string):** The reason of the request failure.

---

### `HTTP_Respond`

Triggered when a HTTP response is received.

```lua
function _HTTP_Respond(requestID, response)
	--Content run when the event is triggered
end
```

#### Arguments:

- **requestID (number):** The requestID returned by WEB.send().
- **response ([[WEB/response|WEB.response-Object]]):** The content of the response.

---

## Objects:

- [[response|WEB.response-Object]]: The response table returnd when a HTTP response is received.
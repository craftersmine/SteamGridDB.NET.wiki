# craftersmine.SteamGridDB.Net

<table>
<tbody>
<tr>
<td><a href="#exceptiontype">ExceptionType</a></td>
<td><a href="#invalidmimetypeexception">InvalidMimeTypeException</a></td>
</tr>
<tr>
<td><a href="#steamgriddbbadrequestexception">SteamGridDbBadRequestException</a></td>
<td><a href="#steamgriddbexception">SteamGridDbException</a></td>
</tr>
<tr>
<td><a href="#steamgriddbforbiddenexception">SteamGridDbForbiddenException</a></td>
<td><a href="#steamgriddbnotfoundexception">SteamGridDbNotFoundException</a></td>
</tr>
<tr>
<td><a href="#steamgriddbunauthorizedexception">SteamGridDbUnauthorizedException</a></td>
<td><a href="#steamauthor">SteamAuthor</a></td>
</tr>
<tr>
<td><a href="#steamgriddb">SteamGridDb</a></td>
<td><a href="#steamgriddbdimensions">SteamGridDbDimensions</a></td>
</tr>
<tr>
<td><a href="#steamgriddbformats">SteamGridDbFormats</a></td>
<td><a href="#steamgriddbgame">SteamGridDbGame</a></td>
</tr>
<tr>
<td><a href="#steamgriddbgameplatform">SteamGridDbGamePlatform</a></td>
<td><a href="#steamgriddbgrid">SteamGridDbGrid</a></td>
</tr>
<tr>
<td><a href="#steamgriddbhero">SteamGridDbHero</a></td>
<td><a href="#steamgriddbicon">SteamGridDbIcon</a></td>
</tr>
<tr>
<td><a href="#steamgriddblogo">SteamGridDbLogo</a></td>
<td><a href="#steamgriddbobject">SteamGridDbObject</a></td>
</tr>
<tr>
<td><a href="#steamgriddbresponse">SteamGridDbResponse</a></td>
<td><a href="#steamgriddbstyles">SteamGridDbStyles</a></td>
</tr>
<tr>
<td><a href="#steamgriddbtypes">SteamGridDbTypes</a></td>
<td></td>
</tr>
</tbody>
</table>

---

## ExceptionType

Contains types of exceptions

---


## InvalidMimeTypeException

The exception that is thrown when data with invalid or unsupported MIME type is provided

---

## SteamGridDbException

The exception that is thrown when generic SteamGridDB or library error occurred

### ExceptionType

Gets a type of exception occurred

### SteamGridDbErrorMessages

Gets an array of SteamGridDB API response error messages, when request is not succeeded

---

## SteamGridDbBadRequestException
_inherited from_ [`SteamGridDbException`](#steamgriddbexception)

The exception that is thrown when a bad request is returned by SteamGridDB API

---

## SteamGridDbForbiddenException
_inherited from_ [`SteamGridDbException`](#steamgriddbexception)

The exception that is thrown when SteamGridDB returns a Forbidden response. Probably because user doesn't own an item


## SteamGridDbNotFoundException
_inherited from_ [`SteamGridDbException`](#steamgriddbexception)

The exception that is thrown when item is not found in SteamGridDB


## SteamGridDbUnauthorizedException
_inherited from_ [`SteamGridDbException`](#steamgriddbexception)

The exception that is thrown when invalid API key is provided

---

## SteamAuthor

Represents a Steam Author information. This class cannot be inherited

### AvatarUrl

Gets a Steam avatar URL of author

### Name

Gets a Steam username of author

### SteamId64

Gets a SteamID64 of author

---

## SteamGridDb

SteamGridDB API main class, get, upload, delete grids/heroes/icons/grids, search for games and get info about games. This class cannot be inherited

### Constructor(apiKey)

Instantiates new instance of SteamGridDB API class.

| Name | Description |
| ---- | ----------- |
| apiKey | *System.String*<br>Your API key to authorize you do things |

*System.ArgumentNullException:* When API key is empty, null or whitespace

### ApiKey

Gets current API key string

### BaseAddress

Base SteamGridDB API URI address

### CancelPendingRequests

Cancels all HTTP client pending requests

### DeleteGridAsync(gridId)

Removes single <a href="#steamgriddbgrid">SteamGridDbGrid</a> with specified ID from server

| Name | Description |
| ---- | ----------- |
| gridId | *System.Int32*<br>ID of <a href="#steamgriddbgrid">SteamGridDbGrid</a> object to remove |

#### Returns

 if successfully removed, otherwise  or thrown exception

*Exceptions.SteamGridDbNotFoundException:* When item is not found on server

*Exceptions.SteamGridDbUnauthorizedException:* When your API key is invalid, not set, or you've reset it on API preferences page and use old one

*Exceptions.SteamGridDbBadRequestException:* When library makes invalid request to server due to invalid URI generated

*Exceptions.SteamGridDbForbiddenException:* When you don't have permissions to perform action on item, probably because you don't own item

*Exceptions.SteamGridDbException:* When unknown exception occurred in request

### DeleteGridsAsync(gridIds)

Removes <a href="#steamgriddbgrid">SteamGridDbGrid</a> with specified IDs from server

| Name | Description |
| ---- | ----------- |
| gridIds | *System.Int32[]*<br>List of IDs of <a href="#steamgriddbgrid">SteamGridDbGrid</a> objects |

#### Returns

 if successfully removed, otherwise  or thrown exception

*Exceptions.SteamGridDbNotFoundException:* When item is not found on server

*Exceptions.SteamGridDbUnauthorizedException:* When your API key is invalid, not set, or you've reset it on API preferences page and use old one

*Exceptions.SteamGridDbBadRequestException:* When library makes invalid request to server due to invalid URI generated

*Exceptions.SteamGridDbForbiddenException:* When you don't have permissions to perform action on item, probably because you don't own item

*Exceptions.SteamGridDbException:* When unknown exception occurred in request

### DeleteHeroAsync(heroId)

Removes single <a href="#steamgriddbhero">SteamGridDbHero</a> with specified ID from server

| Name | Description |
| ---- | ----------- |
| heroId | *System.Int32*<br>ID of <a href="#steamgriddbhero">SteamGridDbHero</a> object to remove |

#### Returns

 if successfully removed, otherwise  or thrown exception

*Exceptions.SteamGridDbNotFoundException:* When item is not found on server

*Exceptions.SteamGridDbUnauthorizedException:* When your API key is invalid, not set, or you've reset it on API preferences page and use old one

*Exceptions.SteamGridDbBadRequestException:* When library makes invalid request to server due to invalid URI generated

*Exceptions.SteamGridDbForbiddenException:* When you don't have permissions to perform action on item, probably because you don't own item

*Exceptions.SteamGridDbException:* When unknown exception occurred in request

### DeleteHeroesAsync(heroIds)

Removes <a href="#steamgriddbhero">SteamGridDbHero</a> with specified IDs from server

| Name | Description |
| ---- | ----------- |
| heroIds | *System.Int32[]*<br>List of IDs of <a href="#steamgriddbhero">SteamGridDbHero</a> objects |

#### Returns

 if successfully removed, otherwise  or thrown exception

*Exceptions.SteamGridDbNotFoundException:* When item is not found on server

*Exceptions.SteamGridDbUnauthorizedException:* When your API key is invalid, not set, or you've reset it on API preferences page and use old one

*Exceptions.SteamGridDbBadRequestException:* When library makes invalid request to server due to invalid URI generated

*Exceptions.SteamGridDbForbiddenException:* When you don't have permissions to perform action on item, probably because you don't own item

*Exceptions.SteamGridDbException:* When unknown exception occurred in request

### DeleteIconAsync(iconId)

Removes single <a href="#steamgriddbicon">SteamGridDbIcon</a> with specified ID from server

| Name | Description |
| ---- | ----------- |
| iconId | *System.Int32*<br>ID of <a href="#steamgriddbicon">SteamGridDbIcon</a> object to remove |

#### Returns

 if successfully removed, otherwise  or thrown exception

*Exceptions.SteamGridDbNotFoundException:* When item is not found on server

*Exceptions.SteamGridDbUnauthorizedException:* When your API key is invalid, not set, or you've reset it on API preferences page and use old one

*Exceptions.SteamGridDbBadRequestException:* When library makes invalid request to server due to invalid URI generated

*Exceptions.SteamGridDbForbiddenException:* When you don't have permissions to perform action on item, probably because you don't own item

*Exceptions.SteamGridDbException:* When unknown exception occurred in request

### DeleteIconsAsync(iconIds)

Removes <a href="#steamgriddbicon">SteamGridDbIcon</a> with specified IDs from server

| Name | Description |
| ---- | ----------- |
| iconIds | *System.Int32[]*<br>List of IDs of <a href="#steamgriddbicon">SteamGridDbIcon</a> objects |

#### Returns

 if successfully removed, otherwise  or thrown exception

*Exceptions.SteamGridDbNotFoundException:* When item is not found on server

*Exceptions.SteamGridDbUnauthorizedException:* When your API key is invalid, not set, or you've reset it on API preferences page and use old one

*Exceptions.SteamGridDbBadRequestException:* When library makes invalid request to server due to invalid URI generated

*Exceptions.SteamGridDbForbiddenException:* When you don't have permissions to perform action on item, probably because you don't own item

*Exceptions.SteamGridDbException:* When unknown exception occurred in request

### DeleteLogoAsync(logoId)

Removes single <a href="#steamgriddblogo">SteamGridDbLogo</a> with specified ID from server

| Name | Description |
| ---- | ----------- |
| logoId | *System.Int32*<br>ID of <a href="#steamgriddblogo">SteamGridDbLogo</a> object to remove |

#### Returns

 if successfully removed, otherwise  or thrown exception

*Exceptions.SteamGridDbNotFoundException:* When item is not found on server

*Exceptions.SteamGridDbUnauthorizedException:* When your API key is invalid, not set, or you've reset it on API preferences page and use old one

*Exceptions.SteamGridDbBadRequestException:* When library makes invalid request to server due to invalid URI generated

*Exceptions.SteamGridDbForbiddenException:* When you don't have permissions to perform action on item, probably because you don't own item

*Exceptions.SteamGridDbException:* When unknown exception occurred in request

### DeleteLogosAsync(logoIds)

Removes <a href="#steamgriddblogo">SteamGridDbLogo</a> with specified IDs from server

| Name | Description |
| ---- | ----------- |
| logoIds | *System.Int32[]*<br>List of IDs of <a href="#steamgriddblogo">SteamGridDbLogo</a> objects |

#### Returns

 if successfully removed, otherwise  or thrown exception

*Exceptions.SteamGridDbNotFoundException:* When item is not found on server

*Exceptions.SteamGridDbUnauthorizedException:* When your API key is invalid, not set, or you've reset it on API preferences page and use old one

*Exceptions.SteamGridDbBadRequestException:* When library makes invalid request to server due to invalid URI generated

*Exceptions.SteamGridDbForbiddenException:* When you don't have permissions to perform action on item, probably because you don't own item

*Exceptions.SteamGridDbException:* When unknown exception occurred in request

### Dispose

Cancels all pending requests, closes HTTP client and releases all resources used by object

### GetGameByIdAsync(id)

Gets game information from SteamGridDB server by SteamGridDB game ID

| Name | Description |
| ---- | ----------- |
| id | *System.Int32*<br>SteamGridDB specific game ID |

#### Returns

Game information <a href="#steamgriddbgame">SteamGridDbGame</a> object if succeeded

*Exceptions.SteamGridDbNotFoundException:* When item is not found on server

*Exceptions.SteamGridDbUnauthorizedException:* When your API key is invalid, not set, or you've reset it on API preferences page and use old one

*Exceptions.SteamGridDbBadRequestException:* When library makes invalid request to server due to invalid URI generated

*Exceptions.SteamGridDbForbiddenException:* When you don't have permissions to perform action on item, probably because you don't own item

*Exceptions.SteamGridDbException:* When unknown exception occurred in request

### GetGameBySteamIdAsync(steamId)

Gets game information from SteamGridDB server by game Steam app ID

| Name | Description |
| ---- | ----------- |
| steamId | *System.Int32*<br>Steam specific App ID. Can be seen in URL of game Steam store page |

#### Returns

Game information <a href="#steamgriddbgame">SteamGridDbGame</a> object if succeeded

*Exceptions.SteamGridDbNotFoundException:* When item is not found on server

*Exceptions.SteamGridDbUnauthorizedException:* When your API key is invalid, not set, or you've reset it on API preferences page and use old one

*Exceptions.SteamGridDbBadRequestException:* When library makes invalid request to server due to invalid URI generated

*Exceptions.SteamGridDbForbiddenException:* When you don't have permissions to perform action on item, probably because you don't own item

*Exceptions.SteamGridDbException:* When unknown exception occurred in request

### GetGridsByGameIdAsync(gameId, nsfw, humorous, styles, dimensions, formats, types)

Gets <a href="#steamgriddbgrid">SteamGridDbGrid</a> array for specified game with specified filters

| Name | Description |
| ---- | ----------- |
| gameId | *System.Int32*<br>SteamGridDB game ID of game |
| nsfw | *System.Boolean*<br>Include Non-Suitable-For-Work results, default  |
| humorous | *System.Boolean*<br>Include humorous results, default  |
| styles | *craftersmine.SteamGridDBNet.SteamGridDbStyles*<br>Bitmask for styles filter. Allowed values see in <a href="#steamgriddbstyles.allgrids">SteamGridDbStyles.AllGrids</a> |
| dimensions | *craftersmine.SteamGridDBNet.SteamGridDbDimensions*<br>Bitmask for dimensions filter. Allowed values see in <a href="#steamgriddbdimensions.allgrids">SteamGridDbDimensions.AllGrids</a> |
| formats | *craftersmine.SteamGridDBNet.SteamGridDbFormats*<br>Bitmask for formats/mimes filter. Allowed values see in <a href="#steamgriddbformats.all">SteamGridDbFormats.All</a> |
| types | *craftersmine.SteamGridDBNet.SteamGridDbTypes*<br>Bitmask for type of image, animated or static. <a href="#steamgriddbtypes.all">SteamGridDbTypes.All</a> |

#### Returns

<a href="#steamgriddbgrid">SteamGridDbGrid</a> array of results

*Exceptions.SteamGridDbNotFoundException:* When item is not found on server

*Exceptions.SteamGridDbUnauthorizedException:* When your API key is invalid, not set, or you've reset it on API preferences page and use old one

*Exceptions.SteamGridDbBadRequestException:* When library makes invalid request to server due to invalid URI generated

*Exceptions.SteamGridDbForbiddenException:* When you don't have permissions to perform action on item, probably because you don't own item

*Exceptions.SteamGridDbException:* When unknown exception occurred in request

### GetGridsByPlatformGameIdAsync(platform, platformGameId, nsfw, humorous, styles, dimensions, formats, types)

Gets <a href="#steamgriddbgrid">SteamGridDbGrid</a> array for specified game by selected platform and platform specific Game ID (like Steam App ID) with specified filters

| Name | Description |
| ---- | ----------- |
| platform | *craftersmine.SteamGridDBNet.SteamGridDbGamePlatform*<br>Platform of which items get |
| platformGameId | *System.Int32*<br>Platform specific game ID of game |
| nsfw | *System.Boolean*<br>Include Non-Suitable-For-Work results, default  |
| humorous | *System.Boolean*<br>Include humorous results, default  |
| styles | *craftersmine.SteamGridDBNet.SteamGridDbStyles*<br>Bitmask for styles filter. Allowed values see in <a href="#steamgriddbstyles.allgrids">SteamGridDbStyles.AllGrids</a> |
| dimensions | *craftersmine.SteamGridDBNet.SteamGridDbDimensions*<br>Bitmask for dimensions filter. Allowed values see in <a href="#steamgriddbdimensions.allgrids">SteamGridDbDimensions.AllGrids</a> |
| formats | *craftersmine.SteamGridDBNet.SteamGridDbFormats*<br>Bitmask for formats/mimes filter. Allowed values see in <a href="#steamgriddbformats.all">SteamGridDbFormats.All</a> |
| types | *craftersmine.SteamGridDBNet.SteamGridDbTypes*<br>Bitmask for type of image, animated or static. <a href="#steamgriddbtypes.all">SteamGridDbTypes.All</a> |

#### Returns

<a href="#steamgriddbgrid">SteamGridDbGrid</a> array of results

*Exceptions.SteamGridDbNotFoundException:* When item is not found on server

*Exceptions.SteamGridDbUnauthorizedException:* When your API key is invalid, not set, or you've reset it on API preferences page and use old one

*Exceptions.SteamGridDbBadRequestException:* When library makes invalid request to server due to invalid URI generated

*Exceptions.SteamGridDbForbiddenException:* When you don't have permissions to perform action on item, probably because you don't own item

*Exceptions.SteamGridDbException:* When unknown exception occurred in request

*System.ArgumentException:* When more than one platform selected

### GetHeroesByGameIdAsync(gameId, nsfw, humorous, styles, dimensions, formats, types)

Gets <a href="#steamgriddbhero">SteamGridDbHero</a> array for specified game with specified filters

| Name | Description |
| ---- | ----------- |
| gameId | *System.Int32*<br>SteamGridDB game ID of game |
| nsfw | *System.Boolean*<br>Include Non-Suitable-For-Work results, default  |
| humorous | *System.Boolean*<br>Include humorous results, default  |
| styles | *craftersmine.SteamGridDBNet.SteamGridDbStyles*<br>Bitmask for styles filter. Allowed values see in <a href="#steamgriddbstyles.allheroes">SteamGridDbStyles.AllHeroes</a> |
| dimensions | *craftersmine.SteamGridDBNet.SteamGridDbDimensions*<br>Bitmask for dimensions filter. Allowed values see in <a href="#steamgriddbdimensions.allheroes">SteamGridDbDimensions.AllHeroes</a> |
| formats | *craftersmine.SteamGridDBNet.SteamGridDbFormats*<br>Bitmask for formats/mimes filter. Allowed values see in <a href="#steamgriddbformats.all">SteamGridDbFormats.All</a> |
| types | *craftersmine.SteamGridDBNet.SteamGridDbTypes*<br>Bitmask for type of image, animated or static. <a href="#steamgriddbtypes.all">SteamGridDbTypes.All</a> |

#### Returns

<a href="#steamgriddbgrid">SteamGridDbGrid</a> array of results

*Exceptions.SteamGridDbNotFoundException:* When item is not found on server

*Exceptions.SteamGridDbUnauthorizedException:* When your API key is invalid, not set, or you've reset it on API preferences page and use old one

*Exceptions.SteamGridDbBadRequestException:* When library makes invalid request to server due to invalid URI generated

*Exceptions.SteamGridDbForbiddenException:* When you don't have permissions to perform action on item, probably because you don't own item

*Exceptions.SteamGridDbException:* When unknown exception occurred in request

### GetHeroesByPlatformGameIdAsync(platform, platformGameId, nsfw, humorous, styles, dimensions, formats, types)

Gets <a href="#steamgriddbhero">SteamGridDbHero</a> array for specified game by selected platform and platform specific Game ID (like Steam App ID) with specified filters

| Name | Description |
| ---- | ----------- |
| platform | *craftersmine.SteamGridDBNet.SteamGridDbGamePlatform*<br>Platform of which items get |
| platformGameId | *System.Int32*<br>Platform specific game ID of game |
| nsfw | *System.Boolean*<br>Include Non-Suitable-For-Work results, default  |
| humorous | *System.Boolean*<br>Include humorous results, default  |
| styles | *craftersmine.SteamGridDBNet.SteamGridDbStyles*<br>Bitmask for styles filter. Allowed values see in <a href="#steamgriddbstyles.allheroes">SteamGridDbStyles.AllHeroes</a> |
| dimensions | *craftersmine.SteamGridDBNet.SteamGridDbDimensions*<br>Bitmask for dimensions filter. Allowed values see in <a href="#steamgriddbdimensions.allheroes">SteamGridDbDimensions.AllHeroes</a> |
| formats | *craftersmine.SteamGridDBNet.SteamGridDbFormats*<br>Bitmask for formats/mimes filter. Allowed values see in <a href="#steamgriddbformats.all">SteamGridDbFormats.All</a> |
| types | *craftersmine.SteamGridDBNet.SteamGridDbTypes*<br>Bitmask for type of image, animated or static. <a href="#steamgriddbtypes.all">SteamGridDbTypes.All</a> |

#### Returns

<a href="#steamgriddbgrid">SteamGridDbGrid</a> array of results

*Exceptions.SteamGridDbNotFoundException:* When item is not found on server

*Exceptions.SteamGridDbUnauthorizedException:* When your API key is invalid, not set, or you've reset it on API preferences page and use old one

*Exceptions.SteamGridDbBadRequestException:* When library makes invalid request to server due to invalid URI generated

*Exceptions.SteamGridDbForbiddenException:* When you don't have permissions to perform action on item, probably because you don't own item

*Exceptions.SteamGridDbException:* When unknown exception occurred in request

*System.ArgumentException:* When more than one platform selected

### GetIconsByGameIdAsync(gameId, nsfw, humorous, styles, formats, types)

Gets <a href="#steamgriddbicon">SteamGridDbIcon</a> array for specified game with specified filters

| Name | Description |
| ---- | ----------- |
| gameId | *System.Int32*<br>SteamGridDB game ID of game |
| nsfw | *System.Boolean*<br>Include Non-Suitable-For-Work results, default  |
| humorous | *System.Boolean*<br>Include humorous results, default  |
| styles | *craftersmine.SteamGridDBNet.SteamGridDbStyles*<br>Bitmask for styles filter. Allowed values see in <a href="#steamgriddbstyles.allicons">SteamGridDbStyles.AllIcons</a> |
| formats | *craftersmine.SteamGridDBNet.SteamGridDbFormats*<br>Bitmask for formats/mimes filter. Allowed values see in <a href="#steamgriddbformats.allicons">SteamGridDbFormats.AllIcons</a> |
| types | *craftersmine.SteamGridDBNet.SteamGridDbTypes*<br>Bitmask for type of image, animated or static. <a href="#steamgriddbtypes.all">SteamGridDbTypes.All</a> |

#### Returns

<a href="#steamgriddbgrid">SteamGridDbGrid</a> array of results

*Exceptions.SteamGridDbNotFoundException:* When item is not found on server

*Exceptions.SteamGridDbUnauthorizedException:* When your API key is invalid, not set, or you've reset it on API preferences page and use old one

*Exceptions.SteamGridDbBadRequestException:* When library makes invalid request to server due to invalid URI generated

*Exceptions.SteamGridDbForbiddenException:* When you don't have permissions to perform action on item, probably because you don't own item

*Exceptions.SteamGridDbException:* When unknown exception occurred in request

### GetIconsByPlatformGameIdAsync(platform, platformGameId, nsfw, humorous, styles, formats, types)

Gets <a href="#steamgriddbicon">SteamGridDbIcon</a> array for specified game by selected platform and platform specific Game ID (like Steam App ID) with specified filters

| Name | Description |
| ---- | ----------- |
| platform | *craftersmine.SteamGridDBNet.SteamGridDbGamePlatform*<br>Platform of which items get |
| platformGameId | *System.Int32*<br>Platform specific game ID of game |
| nsfw | *System.Boolean*<br>Include Non-Suitable-For-Work results, default  |
| humorous | *System.Boolean*<br>Include humorous results, default  |
| styles | *craftersmine.SteamGridDBNet.SteamGridDbStyles*<br>Bitmask for styles filter. Allowed values see in <a href="#steamgriddbstyles.allicons">SteamGridDbStyles.AllIcons</a> |
| formats | *craftersmine.SteamGridDBNet.SteamGridDbFormats*<br>Bitmask for formats/mimes filter. Allowed values see in <a href="#steamgriddbformats.allicons">SteamGridDbFormats.AllIcons</a> |
| types | *craftersmine.SteamGridDBNet.SteamGridDbTypes*<br>Bitmask for type of image, animated or static. <a href="#steamgriddbtypes.all">SteamGridDbTypes.All</a> |

#### Returns

<a href="#steamgriddbgrid">SteamGridDbGrid</a> array of results

*Exceptions.SteamGridDbNotFoundException:* When item is not found on server

*Exceptions.SteamGridDbUnauthorizedException:* When your API key is invalid, not set, or you've reset it on API preferences page and use old one

*Exceptions.SteamGridDbBadRequestException:* When library makes invalid request to server due to invalid URI generated

*Exceptions.SteamGridDbForbiddenException:* When you don't have permissions to perform action on item, probably because you don't own item

*Exceptions.SteamGridDbException:* When unknown exception occurred in request

*System.ArgumentException:* When more than one platform selected

### GetLogosByGameIdAsync(gameId, nsfw, humorous, styles, formats, types)

Gets <a href="#steamgriddblogo">SteamGridDbLogo</a> array for specified game with specified filters

| Name | Description |
| ---- | ----------- |
| gameId | *System.Int32*<br>SteamGridDB game ID of game |
| nsfw | *System.Boolean*<br>Include Non-Suitable-For-Work results, default  |
| humorous | *System.Boolean*<br>Include humorous results, default  |
| styles | *craftersmine.SteamGridDBNet.SteamGridDbStyles*<br>Bitmask for styles filter. Allowed values see in <a href="#steamgriddbstyles.alllogos">SteamGridDbStyles.AllLogos</a> |
| formats | *craftersmine.SteamGridDBNet.SteamGridDbFormats*<br>Bitmask for formats/mimes filter. Allowed values see in <a href="#steamgriddbformats.all">SteamGridDbFormats.All</a> |
| types | *craftersmine.SteamGridDBNet.SteamGridDbTypes*<br>Bitmask for type of image, animated or static. <a href="#steamgriddbtypes.all">SteamGridDbTypes.All</a> |

#### Returns

<a href="#steamgriddbgrid">SteamGridDbGrid</a> array of results

*Exceptions.SteamGridDbNotFoundException:* When item is not found on server

*Exceptions.SteamGridDbUnauthorizedException:* When your API key is invalid, not set, or you've reset it on API preferences page and use old one

*Exceptions.SteamGridDbBadRequestException:* When library makes invalid request to server due to invalid URI generated

*Exceptions.SteamGridDbForbiddenException:* When you don't have permissions to perform action on item, probably because you don't own item

*Exceptions.SteamGridDbException:* When unknown exception occurred in request

### GetLogosByPlatformGameIdAsync(platform, platformGameId, nsfw, humorous, styles, formats, types)

Gets <a href="#steamgriddblogo">SteamGridDbLogo</a> array for specified game by selected platform and platform specific Game ID (like Steam App ID) with specified filters

| Name | Description |
| ---- | ----------- |
| platform | *craftersmine.SteamGridDBNet.SteamGridDbGamePlatform*<br>Platform of which items get |
| platformGameId | *System.Int32*<br>Platform specific game ID of game |
| nsfw | *System.Boolean*<br>Include Non-Suitable-For-Work results, default  |
| humorous | *System.Boolean*<br>Include humorous results, default  |
| styles | *craftersmine.SteamGridDBNet.SteamGridDbStyles*<br>Bitmask for styles filter. Allowed values see in <a href="#steamgriddbstyles.alllogos">SteamGridDbStyles.AllLogos</a> |
| formats | *craftersmine.SteamGridDBNet.SteamGridDbFormats*<br>Bitmask for formats/mimes filter. Allowed values see in <a href="#steamgriddbformats.all">SteamGridDbFormats.All</a> |
| types | *craftersmine.SteamGridDBNet.SteamGridDbTypes*<br>Bitmask for type of image, animated or static. <a href="#steamgriddbtypes.all">SteamGridDbTypes.All</a> |

#### Returns

<a href="#steamgriddbgrid">SteamGridDbGrid</a> array of results

*Exceptions.SteamGridDbNotFoundException:* When item is not found on server

*Exceptions.SteamGridDbUnauthorizedException:* When your API key is invalid, not set, or you've reset it on API preferences page and use old one

*Exceptions.SteamGridDbBadRequestException:* When library makes invalid request to server due to invalid URI generated

*Exceptions.SteamGridDbForbiddenException:* When you don't have permissions to perform action on item, probably because you don't own item

*Exceptions.SteamGridDbException:* When unknown exception occurred in request

*System.ArgumentException:* When more than one platform selected

### SearchForGamesAsync(searchTerm)

Searches for <a href="#steamgriddbgame">SteamGridDbGame</a> object array by specified search term

| Name | Description |
| ---- | ----------- |
| searchTerm | *System.String*<br>Search term query string |

#### Returns

Array of <a href="#steamgriddbgame">SteamGridDbGame</a> objects, otherwise empty array or null

*Exceptions.SteamGridDbNotFoundException:* When item is not found on server

*Exceptions.SteamGridDbUnauthorizedException:* When your API key is invalid, not set, or you've reset it on API preferences page and use old one

*Exceptions.SteamGridDbBadRequestException:* When library makes invalid request to server due to invalid URI generated

*Exceptions.SteamGridDbForbiddenException:* When you don't have permissions to perform action on item, probably because you don't own item

*Exceptions.SteamGridDbException:* When unknown exception occurred in request

### Timeout

Gets or sets connection timeout time span

### UploadGridAsync(gameId, imageStream, style)

Uploads image from <a href="#system.io.stream">System.IO.Stream</a> as <a href="#steamgriddbgrid">SteamGridDbGrid</a> to SteamGridDB

| Name | Description |
| ---- | ----------- |
| gameId | *System.Int32*<br>SteamGridDB Game ID |
| imageStream | *System.IO.Stream*<br><a href="#system.io.stream">System.IO.Stream</a> of data, that represents an image. Must contain data following MIME types: image/png, image/jpeg |
| style | *craftersmine.SteamGridDBNet.SteamGridDbStyles*<br>Style of Grid image for filters |

#### Returns

 if image uploaded correctly, otherwise  or exception will be thrown

*Exceptions.SteamGridDbNotFoundException:* When item is not found on server

*Exceptions.SteamGridDbUnauthorizedException:* When your API key is invalid, not set, or you've reset it on API preferences page and use old one

*Exceptions.SteamGridDbBadRequestException:* When library makes invalid request to server due to invalid URI generated

*Exceptions.SteamGridDbForbiddenException:* When you don't have permissions to perform action on item, probably because you don't own item

*Exceptions.SteamGridDbException:* When unknown exception occurred in request

*System.ArgumentException:* When more then one style selected

*System.ArgumentOutOfRangeException:* When stream is empty or has length of 0

*Exceptions.InvalidMimeTypeException:* When data in stream doesn't represent correct MIME type

### UploadGridFromFileAsync(gameId, filePath, style)

Uploads image from file as <a href="#steamgriddbgrid">SteamGridDbGrid</a> to SteamGridDB

| Name | Description |
| ---- | ----------- |
| gameId | *System.Int32*<br>SteamGridDB Game ID |
| filePath | *System.String*<br>Full path to the file that represents an image. Must contain data following MIME types: image/png, image/jpeg |
| style | *craftersmine.SteamGridDBNet.SteamGridDbStyles*<br>Style of Grid image for filters |

#### Returns

 if image uploaded correctly, otherwise  or exception will be thrown

*Exceptions.SteamGridDbNotFoundException:* When item is not found on server

*Exceptions.SteamGridDbUnauthorizedException:* When your API key is invalid, not set, or you've reset it on API preferences page and use old one

*Exceptions.SteamGridDbBadRequestException:* When library makes invalid request to server due to invalid URI generated

*Exceptions.SteamGridDbForbiddenException:* When you don't have permissions to perform action on item, probably because you don't own item

*Exceptions.SteamGridDbException:* When unknown exception occurred in request

*System.ArgumentException:* When more then one style selected

*System.ArgumentOutOfRangeException:* When stream is empty or has length of 0

*Exceptions.InvalidMimeTypeException:* When data in stream doesn't represent correct MIME type

### UploadHeroAsync(gameId, imageStream, style)

Uploads image from <a href="#system.io.stream">System.IO.Stream</a> as <a href="#steamgriddbhero">SteamGridDbHero</a> to SteamGridDB

| Name | Description |
| ---- | ----------- |
| gameId | *System.Int32*<br>SteamGridDB Game ID |
| imageStream | *System.IO.Stream*<br><a href="#system.io.stream">System.IO.Stream</a> of data, that represents an image. Must contain data following MIME types: image/png, image/jpeg |
| style | *craftersmine.SteamGridDBNet.SteamGridDbStyles*<br>Style of Hero image for filters |

#### Returns

 if image uploaded correctly, otherwise  or exception will be thrown

*Exceptions.SteamGridDbNotFoundException:* When item is not found on server

*Exceptions.SteamGridDbUnauthorizedException:* When your API key is invalid, not set, or you've reset it on API preferences page and use old one

*Exceptions.SteamGridDbBadRequestException:* When library makes invalid request to server due to invalid URI generated

*Exceptions.SteamGridDbForbiddenException:* When you don't have permissions to perform action on item, probably because you don't own item

*Exceptions.SteamGridDbException:* When unknown exception occurred in request

*System.ArgumentException:* When more then one style selected

*System.ArgumentOutOfRangeException:* When stream is empty or has length of 0

*Exceptions.InvalidMimeTypeException:* When data in stream doesn't represent correct MIME type

### UploadHeroFromFileAsync(gameId, filePath, style)

Uploads image from file as <a href="#steamgriddbhero">SteamGridDbHero</a> to SteamGridDB

| Name | Description |
| ---- | ----------- |
| gameId | *System.Int32*<br>SteamGridDB Game ID |
| filePath | *System.String*<br>Full path to the file that represents an image. Must contain data following MIME types: image/png, image/jpeg |
| style | *craftersmine.SteamGridDBNet.SteamGridDbStyles*<br>Style of Hero image for filters |

#### Returns

 if image uploaded correctly, otherwise  or exception will be thrown

*Exceptions.SteamGridDbNotFoundException:* When item is not found on server

*Exceptions.SteamGridDbUnauthorizedException:* When your API key is invalid, not set, or you've reset it on API preferences page and use old one

*Exceptions.SteamGridDbBadRequestException:* When library makes invalid request to server due to invalid URI generated

*Exceptions.SteamGridDbForbiddenException:* When you don't have permissions to perform action on item, probably because you don't own item

*Exceptions.SteamGridDbException:* When unknown exception occurred in request

*System.ArgumentException:* When more then one style selected

*System.ArgumentOutOfRangeException:* When stream is empty or has length of 0

*Exceptions.InvalidMimeTypeException:* When data in stream doesn't represent correct MIME type

### UploadIconAsync(gameId, imageStream)

Uploads image from <a href="#system.io.stream">System.IO.Stream</a> as <a href="#steamgriddbicon">SteamGridDbIcon</a> to SteamGridDB

| Name | Description |
| ---- | ----------- |
| gameId | *System.Int32*<br>SteamGridDB Game ID |
| imageStream | *System.IO.Stream*<br><a href="#system.io.stream">System.IO.Stream</a> of data, that represents an image. Must contain data following MIME types: image/png, image/vnd.microsoft.icon (.ico file) |

#### Returns

 if image uploaded correctly, otherwise  or exception will be thrown

*Exceptions.SteamGridDbNotFoundException:* When item is not found on server

*Exceptions.SteamGridDbUnauthorizedException:* When your API key is invalid, not set, or you've reset it on API preferences page and use old one

*Exceptions.SteamGridDbBadRequestException:* When library makes invalid request to server due to invalid URI generated

*Exceptions.SteamGridDbForbiddenException:* When you don't have permissions to perform action on item, probably because you don't own item

*Exceptions.SteamGridDbException:* When unknown exception occurred in request

*System.ArgumentOutOfRangeException:* When stream is empty or has length of 0

*Exceptions.InvalidMimeTypeException:* When data in stream doesn't represent correct MIME type

### UploadIconFromFileAsync(gameId, filePath)

Uploads image from file as <a href="#steamgriddbgrid">SteamGridDbGrid</a> to SteamGridDB

| Name | Description |
| ---- | ----------- |
| gameId | *System.Int32*<br>SteamGridDB Game ID |
| filePath | *System.String*<br>Full path to the file that represents an image. Must contain data following MIME types: image/png, image/vnd.microsoft.icon (.ico file) |

#### Returns

 if image uploaded correctly, otherwise  or exception will be thrown

*Exceptions.SteamGridDbNotFoundException:* When item is not found on server

*Exceptions.SteamGridDbUnauthorizedException:* When your API key is invalid, not set, or you've reset it on API preferences page and use old one

*Exceptions.SteamGridDbBadRequestException:* When library makes invalid request to server due to invalid URI generated

*Exceptions.SteamGridDbForbiddenException:* When you don't have permissions to perform action on item, probably because you don't own item

*Exceptions.SteamGridDbException:* When unknown exception occurred in request

*System.ArgumentOutOfRangeException:* When stream is empty or has length of 0

*Exceptions.InvalidMimeTypeException:* When data in stream doesn't represent correct MIME type

### UploadLogoAsync(gameId, imageStream)

Uploads image from <a href="#system.io.stream">System.IO.Stream</a> as <a href="#steamgriddblogo">SteamGridDbLogo</a> to SteamGridDB

| Name | Description |
| ---- | ----------- |
| gameId | *System.Int32*<br>SteamGridDB Game ID |
| imageStream | *System.IO.Stream*<br><a href="#system.io.stream">System.IO.Stream</a> of data, that represents an image. Must contain data following MIME types: image/png |

#### Returns

 if image uploaded correctly, otherwise  or exception will be thrown

*Exceptions.SteamGridDbNotFoundException:* When item is not found on server

*Exceptions.SteamGridDbUnauthorizedException:* When your API key is invalid, not set, or you've reset it on API preferences page and use old one

*Exceptions.SteamGridDbBadRequestException:* When library makes invalid request to server due to invalid URI generated

*Exceptions.SteamGridDbForbiddenException:* When you don't have permissions to perform action on item, probably because you don't own item

*Exceptions.SteamGridDbException:* When unknown exception occurred in request

*System.ArgumentOutOfRangeException:* When stream is empty or has length of 0

*Exceptions.InvalidMimeTypeException:* When data in stream doesn't represent correct MIME type

### UploadLogoFromFileAsync(gameId, filePath)

Uploads image from file as <a href="#steamgriddblogo">SteamGridDbLogo</a> to SteamGridDB

| Name | Description |
| ---- | ----------- |
| gameId | *System.Int32*<br>SteamGridDB Game ID |
| filePath | *System.String*<br>Full path to the file that represents an image. Must contain data following MIME types: image/png |

#### Returns

 if image uploaded correctly, otherwise  or exception will be thrown

*Exceptions.SteamGridDbNotFoundException:* When item is not found on server

*Exceptions.SteamGridDbUnauthorizedException:* When your API key is invalid, not set, or you've reset it on API preferences page and use old one

*Exceptions.SteamGridDbBadRequestException:* When library makes invalid request to server due to invalid URI generated

*Exceptions.SteamGridDbForbiddenException:* When you don't have permissions to perform action on item, probably because you don't own item

*Exceptions.SteamGridDbException:* When unknown exception occurred in request

*System.ArgumentOutOfRangeException:* When stream is empty or has length of 0

*Exceptions.InvalidMimeTypeException:* When data in stream doesn't represent correct MIME type

---


## SteamGridDbGame

Represents a Game object from SteamGridDB. This class cannot be inherited

### Name

Gets a name of game

### Platforms

Gets a bitwise mask of platforms on which game is exists

### ReleaseDate

Gets a <a href="#system.datetime">System.DateTime</a> of when the game was released

### Verified

Gets  if game is verified on SteamGridDB, otherwise 

---

## SteamGridDbGrid
_inherited from_ [`SteamGridDbObject`](#steamgriddbobject)

Represents a Grid item from SteamGridDB. This class cannot be inherited

### Tags

Gets a user-specified tags for grid

---

## SteamGridDbHero
_inherited from_ [`SteamGridDbObject`](#steamgriddbobject)

Represents a Hero item from SteamGridDB. This class cannot be inherited

### Tags

Gets a user-specified tags for Hero

---

## SteamGridDbIcon
_inherited from_ [`SteamGridDbObject`](#steamgriddbobject)

Represents an Icon item from SteamGridDB. This class cannot be inherited

---

## SteamGridDbLogo
_inherited from_ [`SteamGridDbObject`](#steamgriddbobject)

Represents a Logo item from SteamGridDB. This class cannot be inherited

---

## SteamGridDbObject

Represents a base object for all SteamGridDB objects, <a href="#steamgriddbgrid">SteamGridDbGrid</a>, <a href="#steamgriddbhero">SteamGridDbHero</a>, <a href="#steamgriddblogo">SteamGridDbLogo</a> and <a href="#steamgriddbicon">SteamGridDbIcon</a>

### Author

Gets a <a href="#steamauthor">SteamAuthor</a> object that created that item

### CanCauseEpilepsy

Gets  if contains content that can cause seizures or epilepsy, otherwise 

### Downvotes

Gets a number of downvotes for item. No official documentation

### Format

Gets item image format

### FullImageUrl

Gets item full image URL

### Height

Gets an item image height

### Id

Gets SteamGridDB item ID

### IsHumorous

Gets `true` if contains humor content, otherwise `false`

### IsLocked

Gets `true` if item is locked by user, otherwise `false`. No official documentation

### IsNsfw

Gets `true` if contains Non-Suitable-For-Work content, otherwise `false`

### Language

Gets item language

### Notes

Gets user specified notes for object

### Score

Gets item Score. No official documentation

### Style

Gets an item style

### ThumbnailImageUrl

Gets item thumbnail image URL

### Upvotes

Gets a number of upvotes for item. No official documentation

### Width

Gets an item image width

---

## SteamGridDbResponse

Represents a SteamGridDB API response object. This class cannot be inherited

### Data

Gets a [Newtonsoft.Json.Linq.JToken](https://www.newtonsoft.com/json/help/html/T_Newtonsoft_Json_Linq_JToken.htm) object of resulting data. Can be null

### Errors

Gets an array of strings that represent error messages of SteamGridDB

### Success

Gets `true` if request succeeded, otherwise `false`

---

## SteamGridDbDimensions

Contains all supported <a href="#steamgriddbgrid">SteamGridDbGrid</a> and <a href="#steamgriddbhero">SteamGridDbHero</a> dimensions

### AllGrids

Contains all supported dimensions for <a href="#steamgriddbgrid">SteamGridDbGrid</a> object: 
<br/>
<a href="#w600h900">SteamGridDbDimensions.W600H900</a><br/>
<a href="#w460h215">SteamGridDbDimensions.W460H215</a><br/>
<a href="#w920h430">SteamGridDbDimensions.W920H430</a><br/>
<a href="#w342h482">SteamGridDbDimensions.W342H482</a><br/>
<a href="#w660h930">SteamGridDbDimensions.W660H930</a><br/>
<a href="#w512h512">SteamGridDbDimensions.W512H512</a><br/>
<a href="#w1024h1024">SteamGridDbDimensions.W1024H1024</a><br/>

### AllHeroes

Contains all supported dimensions for <a href="#steamgriddbhero">SteamGridDbHero</a> object: <br/>
<a href="#w1920h620">SteamGridDbDimensions.W1920H620</a><br/>
<a href="#w3840h1240">SteamGridDbDimensions.W3840H1240</a><br/>
<a href="#w1600h650">SteamGridDbDimensions.W1600H650</a><br/>

### W1024H1024

1024x1024px

### W1600H650

1600x650px

### W1920H620

1920x620px

### W342H482

342x482px

### W3840H1240

3840x1240px

### W460H215

460x215px

### W512H512

512x512px

### W600H900

600x900px

### W660H930

660x930px

### W920H430

920x430px

---

## SteamGridDbFormats

Contains all supported file types/MIME types by SteamGridDB

### All

All types supported by <a href="#steamgriddbgrid">SteamGridDbGrid</a> and <a href="#steamgriddbhero">SteamGridDbHero</a>

### AllIcons

All types supported by <a href="#steamgriddbicon">SteamGridDbIcon</a>

### AllLogos

All types supported by <a href="#steamgriddblogo">SteamGridDbLogo</a>

### Ico

Windows Icon type. image/vnd.microsoft.icon MIME type

### Jpeg

JPEG type. image/jpeg MIME type

### Png

PNG type. image/png MIME type

### Unknown

Unknown type. Only if SteamGridDB returns unknown type to library

### Webp

WEBP type. image/webp MIME type

---

## SteamGridDbGamePlatform

Contains all supported platforms by SteamGridDB. Can be used as bitmask in some cases

### Bnet

Represents Blizzard Battle.Net platform

### Egs

Represents Epic Games Store platform

### Eshop

Represents Nintendo Eshop platform

### Flashpoint

Represents BlueMaxima's Flashpoint platform

### Gog

Represents GOG platform

### Origin

Represents EA Origin platform

### Steam

Represents Valve Steam platform

### Uplay

Represents Ubisoft Connect platform (Uplay before)

---

## SteamGridDbStyles

Contains all supported Style tags on SteamGridDB

### AllGrids

All styles supported by <a href="#steamgriddbgrid">SteamGridDbGrid</a> objects: <br/>
<a href="#alternate">SteamGridDbStyles.Alternate</a><br/>
<a href="#blurred">SteamGridDbStyles.Blurred</a><br/>
<a href="#whitelogo">SteamGridDbStyles.WhiteLogo</a><br/>
<a href="#material">SteamGridDbStyles.Material</a><br/>
<a href="#nologo">SteamGridDbStyles.NoLogo</a><br/>

### AllHeroes

All styles supported by <a href="#steamgriddbhero">SteamGridDbHero</a> objects: <br/>
<a href="#alternate">SteamGridDbStyles.Alternate</a><br/>
<a href="#blurred">SteamGridDbStyles.Blurred</a><br/>
<a href="#material">SteamGridDbStyles.Material</a><br/>

### AllIcons

All styles supported by <a href="#steamgriddbicon">SteamGridDbIcon</a> objects: <br/>
<a href="#official">SteamGridDbStyles.Official</a><br/>
<a href="#custom">SteamGridDbStyles.Custom</a><br/>

### AllLogos

All styles supported by <a href="#steamgriddblogo">SteamGridDbLogo</a> objects: <br/>
<a href="#official">SteamGridDbStyles.Official</a><br/>
<a href="#white">SteamGridDbStyles.White</a><br/>
<a href="#black">SteamGridDbStyles.Black</a><br/>
<a href="#custom">SteamGridDbStyles.Custom</a><br/>


### Alternate

Alternate style

### Black

Completely black logo

### Blurred

Blurred image background style

### Custom

Custom styled

### Material

Material Design or Windows 8-10 tile styled

### NoLogo

Image doesn't contain any logos

### None

No style selected. Only for internal library use

### Official

Official or alike style

### White

Completely white logo

### WhiteLogo

Contains game logo drawn completely in white

---

## SteamGridDbTypes

Contains types of images supported by SteamGridDB

### Animated

Animated image. APNG or WEBP

### Static

Static image. Simple PNG, JPEG or static WEBP

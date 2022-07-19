# Installation

* Install package using IDE NuGet Package Manager by searching `SteamGridDB.NET`

  or

* Use this NuGet command `Install-Package craftersmine.SteamGridDB.Net`

# Using the API
First, instantiate a new instance of `SteamGridDb` class with your API key
```csharp
SteamGridDb sgdb = new SteamGridDb("your_api_key");
```
From now you can call any methods

## SteamGridDB Games
To get SteamGridDB game info use `GetGameByIdAsync()` method. It will return `SteamGridDbGame` object that will contain game info. You can get SteamGridDB game ID by performing [search](#steamgriddb-search).
```csharp
SteamGridDbGame? game = sgdb.GetGameByIdAsync(int gameId);
```
Also you can get `SteamGridDbGame` by Steam AppID using `GetGameBySteamIdAsync()` method.
```csharp
SteamGridDbGame? game = sgdb.GetGameBySteamIdAsync(int steamAppId);
```

## Getting SteamGridDB Items
To get SteamGridDB items (like grids, heroes, icons and logos) for specific game, you can use two methods, by SteamGridDB Game ID, or by Platform specific AppID (like Steam AppID, or GOG AppID). These methods will return similar results.

To get Grids by SteamGridDB Game ID, use `GetGridsByGameIdAsync()` method
```csharp
SteamGridDbGrid[]? grids = sgdb.GetGridsByGameIdAsync(int gameId);
```

To get Grids by Platform specific AppID, use `GetGridsByPlatformGameIdAsync()` method
```csharp
SteamGridDbGrid[]? grids = sgdb.GetGridsByPlatformGameIdAsync(SteamGridDbGamePlatform platform, int plaformGameId);
```

#### If you want to get something else, instead of Grids, use 
```csharp
GetHeroesByGameIdAsync(int gameId);  // same as GetGridsByGameIdAsync(), but for Heroes
GetLogosByGameIdAsync(int gameId);   // same as above, but for Logos
GetIconsByGameIdAsync(int gameId);   // same as above, but for Icons

GetHeroesByPlatformGameIdAsync(SteamGridDbGamePlatform platform, int platformGameId); // same as GetGridsByPlatformGameIdAsync(), but for Heroes
GetLogosByPlatformGameIdAsync(...);  // same as above, but for Logos
GetIconsByPlatformGameIdAsync(...);  // same as above, but for Icons
```
All of these methods have optional parameters for applying filters. For additional information, please refer XML documentation of methods.

## Uploading SteamGridDB items
> While SteamGridDB API support uploading items, to upload items with your name, you should use your account API key.
To upload items to SteamGridDB, use `UploadGridAsync()` or `UploadGridFromFileAsync()` methods. If you want to upload something else, instead of Grids, refer to method naming [here
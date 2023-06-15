Класс `SteamIDs` нужен для быстрого и удобного использования `item_nameid`. Пример использования этого класса:
```
SteamIDs.IsKeepInRAM = true; // указываем что храним данные в RAM
var appDataFolder = Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData);
var folder = System.IO.Path.Join(appDataFolder, "RAWENSOFT");
SteamIDs.SetFolder(folder); // изменяем папку, в которой будет хранится файл steam_ids 
SteamIDs.LoadSteamIDs(); // загружаем данные из файла
```
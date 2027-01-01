# YARE Editor — Yet Another Red Life Editor

An unofficial save editor for Red Life. It runs in your browser: it decrypts an `.es3` save, lets you edit it and download an encrypted copy. No server or installation.

[Русская версия](README.ru.md)

## Quick start

1. Leave the game (or at least the save) and back up `SaveFile.es3`.
2. Put `index.html` and `map.webp` in the same folder (or use **Code → Download ZIP**) and open `index.html` in Chrome or Edge.
3. Select or drop your save file.
4. Make changes and download the copy. The page then treats the written data as the current state.
5. Rename `SaveFile_edited.es3` to `SaveFile.es3`, replace the original and check it in-game.

If you play and save again, open the new save file in the editor.

## Features

### Vehicles
- Problem summary for all vehicles, wash all, remove dents.
- **Status:** problems of the selected vehicle, fuel, mileage, temperature, wash and fix.
- **Service:** battery and fuel; for the Kopek also distributor (−10…+10), carburettor mixture (0–100), idle speed (0–10), oil, wheels (pressure, tread, rims), wheel alignment and part condition.
- **Paint:** part colours, custom images, texture import and ZIP export.

### Player
- Money, needs, dirt, day and time.
- Police: view and clear charges.

### House
- Whitewash, enamel or wash off selected walls (experimental).

### Map
- Vehicles, items and places.
- Search everything lying around; click again to remove the marker.
- The map is optional for save editing, but required for the map background. The editor uses Web Crypto API; GitHub Pages provides HTTPS. If your browser restricts cryptography on local files, use the published HTTPS version or run a local web server.

## Languages

One selector for the game's 21 languages. The interface is translated into English and Russian. In other languages, names come from the game and most of the interface is still in English.

## Limitations

- Some features are tested only in the editor, not in-game, dent removal in particular.
- Behaviour may depend on the game version.
- Gzip-compressed saves can be read; the download is a regular encrypted save.
- Teleporting, job locations and field-work progress are not implemented.

## Privacy and safety

Save files are processed locally in the browser and are not uploaded to a server. The original file is not overwritten. Keep a backup and test the edited copy in-game.

The editor can read gzip-compressed saves, but exporting compressed saves is currently unsupported. Uncompressed JSON saves can also be opened; exporting produces an encrypted save.

## Repository layout

```text
index.html    Editor (HTML, CSS and JavaScript)
map.webp      World map background
README.md     English documentation
README.ru.md  Russian documentation
```

## Disclaimer

Unofficial fan-made tool, not affiliated with the developers or publishers of Red Life. Use at your own risk. Red Life and its associated assets belong to their respective owners.

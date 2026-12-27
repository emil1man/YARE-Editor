# YARE Editor — Yet Another Red Life Editor

A lightweight, unofficial browser-based save editor for Red Life. Decrypt, inspect, edit and re-encrypt `.es3` saves directly in your browser. No server, installation or external libraries required.

[Русская версия](README.ru.md)

## Features

- Interactive world map with vehicle locations, items and distance indicators.
- Edit player money, needs and cleanliness.
- Inspect vehicle condition, clean vehicles and repair selected Kopek parts.
- Repaint installed vehicle parts using a color palette or HEX/RGB values.
- Remove scratches and wheel rust.
- Paint, whitewash or clear selected house walls (experimental).
- Search vehicle parts and inspect tyres and wheels.
- Export an edited, encrypted copy of the save.

The interface is currently in Russian. Some features are experimental and may depend on the game version.

## Getting started

### Online

If GitHub Pages is enabled, open the repository's published page. Upload or drag your `.es3` save into the editor, make changes and download the edited copy.

### Offline

Download `index.html` and `map.webp` into the same folder and open `index.html` in a modern desktop browser (Chrome or Edge recommended). Alternatively, use **Code → Download ZIP** and extract the repository.

The map is optional for save editing, but required for the map background. The editor uses Web Crypto API; GitHub Pages provides HTTPS. If your browser restricts cryptography on local files, use the published HTTPS version or run a local web server.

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

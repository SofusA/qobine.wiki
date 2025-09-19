The RFID player allows users to put on music using RFID tags and an RFID scanner. 
![rfid player](https://github.com/SofusA/qobuz-player/raw/main/assets/rfid-player.gif?raw=true)

## Hardware
- Speaker system with amplifier 
- Raspberry pi 4 or newer
- DAC to go from raspberry pi to amplifier 
- a lot of RFID-tags ([Link to aliexpress](https://www.aliexpress.com/item/32814647380.html))
- usb rfid scanner ([Link to aliexpress](https://www.aliexpress.com/item/32790407197.html))
- Optionally plastic sleeves ([Link to aliexpress](https://www.aliexpress.com/item/1005007369596457.html))

## Album cards
This tool can be used to print album cards: [sofusa/album-card-generator](https://github.com/SofusA/album-card-generator)

## Usage
### Setup
You need to run the `qobuz-player` with both `rfid` and `web` arguments:
```
qobuz-player open --rfid --web
```

### Linking tags with albums or playlists
Click the "Link" button on album or playlist pages, and then scan an RFID tag. Afterwards whenever this tag is scanned, the given album or playlist will be played.

<img src="https://github.com/SofusA/qobuz-player/raw/main/assets/link-album.png?raw=true" width="240">
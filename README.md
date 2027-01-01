![Header](Images/mainheader.png)
<br>

<div align="center" style="max-width: 100%; overflow: visible;">
  <img 
    src="https://github.com/ATOMNFT/Marauder-T-display-TTGO/blob/main/Images/Repolike.svg" 
    style="width: 100%; height: 110px; max-width: 800px;" 
    alt="Responsive SVG">
</div>

<div align="left">


## ⬆ TTGO T-Display 1.22.0in Update Highlights 12/31/26 ⬆ <br> Added New v1.22.0!
* Added battery meter (Being reworked) 
* Added deep sleep function (Hold down scroll button 6 seconds)
* Adjusted font size on statusbar (Being reworked)

## 🐛 Bugs 🐛
* UART not working
* Let me know if you find any


---

📡 TTGO T-Display WiFi Marauder Fork 🚀
A stunning fork of the WiFi Marauder suite, optimized for the TTGO T-Display!
This version introduces exciting new features, bug fixes, and customizations for WiFi/Bluetooth offensive and defensive tasks. Perfect for hobbyists and security enthusiasts!
<br>
Take your TTGO T-Display to the next level with these powerful updates! Contributions and feedback are welcome. 🎉

---

# SD Wiring Diagram
Here is a simple pic to explain wiring up a micro SD module.
![T-display-SD-Pin](Images/T-display-SD-Pin.png)

<hr>

> # 🛠️ **Device Compatibility**
> 
> Successfully tested on:
> - [T-display variant 1](https://a.co/d/aH2SvRw)  
> - [T-display variant 2](https://a.co/d/eFvFgLy)  

<hr>

## ⚡ Simple Flash Method ⚡
* If you're not viewing this page in google chrome you should do so now by right clicking the button and copying the address and opening it with google chrome.
* If you're already in chrome click the button to flash the project onto TTGO T-Display

[![](https://github.com/ATOMNFT/Marauder-T-display-TTGO/blob/main/Images/flashbutton.png)](https://atomnft.github.io/Marauder-T-display-TTGO/flash0.html)

## 🔧 Arduino IDE Source Install (ESP32 Arduino Core 3.3.4)

Use the **Espressif Systems ESP32 Arduino core 3.3.4** for source builds. Other core versions may compile differently or fail to include required ESP32 APIs.

1. Install or update [Arduino IDE](https://www.arduino.cc/en/software).
2. Open **File > Preferences** and add this URL to **Additional boards manager URLs**:
   `https://espressif.github.io/arduino-esp32/package_esp32_index.json`
3. Open **Tools > Board > Boards Manager**, search for `esp32`, and install **esp32 by Espressif Systems**. Select **version 3.3.4** before closing the Boards Manager.
4. Install the project libraries, including **TFT_eSPI**, **ArduinoJson**, **NimBLE-Arduino**, **Adafruit NeoPixel**, **JPEGDecoder**, **lv_arduino**, **MicroNMEA**, **AsyncTCP**, **ESPAsyncWebServer**, **SwitchLib**, **LinkedList**, and **EspSoftwareSerial**, using **Library Manager** or the matching repositories in `.github/workflows/build_push.yml`.
5. Configure the TFT_eSPI library for the TTGO T-Display. It must use `ST7789_2_DRIVER` and the TTGO T-Display pin and backlight settings. The sketch will stop with a clear compile error if the TTGO TFT_eSPI setup is missing or incorrect.
6. Download this repository and open `esp32_marauder/esp32_marauder.ino`.
7. In `esp32_marauder/configs.h`, keep `MARAUDER_TTGO_TDISPLAY` enabled and leave the other board targets disabled. This is already the default configuration.
8. Select **ESP32 Dev Module** under **Tools > Board > ESP32 Arduino**.
9. Set **Flash Size** to **4MB**, **Partition Scheme** to **Minimal SPIFFS (1.9MB APP/190KB SPIFFS)**, and disable PSRAM unless your specific board revision requires it.
10. Select the TTGO T-Display USB port under **Tools > Port**, compile the sketch, and upload it.

If the board does not enter upload mode, hold **BOOT**, press and release **RESET**, then release **BOOT** and start the upload again.

</div>

---
<details>
<summary><h2>ESP32 Marauder Info</h2></summary>

# ESP32 Marauder
<p align="center"><img alt="Marauder logo" src="https://github.com/justcallmekoko/ESP32Marauder/blob/master/pictures/marauder3L.jpg?raw=true" width="300"></p>
<p align="center">
  <b>A suite of WiFi/Bluetooth offensive and defensive tools for the ESP32</b>
  <br><br>
  <a href="https://github.com/justcallmekoko/ESP32Marauder/blob/master/LICENSE"><img alt="License" src="https://img.shields.io/github/license/mashape/apistatus.svg"></a>
  <a href="https://gitter.im/justcallmekoko/ESP32Marauder"><img alt="Gitter" src="https://badges.gitter.im/justcallmekoko/ESP32Marauder.png"/></a>
  <a href="https://github.com/justcallmekoko/ESP32Marauder/releases/latest"><img src="https://img.shields.io/github/downloads/justcallmekoko/ESP32Marauder/total" alt="Downloads"/></a>
  <br>
  <a href="https://twitter.com/intent/follow?screen_name=jcmkyoutube"><img src="https://img.shields.io/twitter/follow/jcmkyoutube?style=social&logo=twitter" alt="Twitter"></a>
  <a href="https://www.instagram.com/just.call.me.koko"><img src="https://img.shields.io/badge/Follow%20Me-Instagram-orange" alt="Instagram"/></a>
  <br><br>
  <a href="https://www.tindie.com/products/justcallmekoko/esp32-marauder/"><img src="https://d2ss6ovg47m0r5.cloudfront.net/badges/tindie-larges.png" alt="I sell on Tindie" width="200" height="104"></a>
  <br>
  <a href="https://www.twitch.tv/willstunforfood"><img src="https://assets.stickpng.com/images/580b57fcd9996e24bc43c540.png" alt="Twitch WillStunForFood" width="200"></a>
</p>
    
# Getting Started
Download the [latest release](https://github.com/justcallmekoko/ESP32Marauder/releases/latest) of the firmware.  

Check out the project [wiki](https://github.com/justcallmekoko/ESP32Marauder/wiki) for a full overview of the ESP32 Marauder

# For Sale Now
You can buy the ESP32 Marauder using [this link](https://www.tindie.com/products/justcallmekoko/esp32-marauder/)

</details>

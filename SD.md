# microSDカードへの書き込み

### 配線

|SD|ESP32|
|:---:|:---:|
|D2| - |
|D3|SS|
|CMD|MOSI|
|VSS|GND|
|VDD|3.3V|
|CLK|SCK|
|VSS|GND|
|D0|MISO|
|D1| - |

※今回はプルアップ抵抗なしで書き込みできました．

![circuit](https://raw.githubusercontent.com/ymt117/esp32-dev/master/esp32_SD/sd_test3.JPG)

### プログラム

ESP32の[サンプルプログラム](https://raw.githubusercontent.com/ymt117/arduino-esp32/master/libraries/SD/examples/SD_Test/SD_Test.ino)を使用します．

### 結果

![result](https://raw.githubusercontent.com/ymt117/esp32-dev/master/esp32_SD/sd_test2.png)
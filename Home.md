Welcome to the esp32-dev wiki!

# 環境
|OS|Windows10|
|:---:|:---:|
|開発環境|Arduino IDE ver 1.8.5|
|ボード|HiLetgo ESP32 ESP-32S NodeMCU開発ボード2.4GHz WiFi + Bluetoothデュアルモード|

# セットアップ
1. Arduino IDEをインストール

公式サイトからインストールする．

2. IDEのボードにESP32を追加する

[GitHubページ](https://github.com/espressif/arduino-esp32)を参考にする．

「Clone or Download」からZIPファイルをダウンロードして解凍する．

「C:\Program Files (x86)\Arduino\hardware\espressif\esp32」の下に解凍した「cores」とか「tools」とかを持ってくる．

「tools」の中にある「get.exe」を実行する．

2~3分くらいかかった．

処理が終わると「xtensa-esp32-elf」等のファイルが作成される．

Arduino IDEを起動して，ボードの選択で「ESP32 Dev Module」が追加されていることを確認する．

3. 書き込み手順

Arduino IDEで書き込みするときは，開発ボードの「EN」と「IO0」の押しながら書込みをする．

コンパイルが終わってボードへの書込みが始まったら，「EN」と「IO0」を離すと書込みが始まる．
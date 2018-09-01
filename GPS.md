# GPSセンサを使用する

1. ESP32のシリアル通信

以下の記事を参考にしました．

[Arduino-ESP32Serial通信](https://qiita.com/T-YOSH/items/0ce41136c535c723affb)

ESP32にはハードウェアシリアルピンが用意されているので，それを使います．

||RX|TX|
|:---:|:---:|:---:|
|UART0|GPIO3|GPIO1|
|UART1|GPIO9|GPIO10|
|UART2|GPIO16|GPIO17|

### 接続
|ESP32|GPS|
|:---:|:---:|
|5V|5V|
|GND|GND|
|GPIO1|RX|
|GPIO3|TX|
|NC|1pps|

### Note

ボードに書き込むときGPSセンサに繋いだままだとうまく書き込めなかった．

~~電圧かシリアル通信系が原因かなあ．~~

#### 追記[2018.9.1]
GPIO1と3はプログラミング用のUARTに使われているため，書き込み時にGPSセンサを接続しているとエラーになる．
### 目次

 - [GPSセンサについて](#gpsセンサについて)
 - [GPSセンサとマイコンの接続](#gpsセンサとマイコンの接続)
 - [ソースコード](#ソースコード)
 - [ソースコードの説明](#ソースコードの説明)


### GPSセンサについて

　100kinSATは秋月電子で購入できるGPSセンサを搭載しています．GPSセンサを使うと衛星から様々な情報を所得することができます．CanSat競技では，センサから緯度・経度の情報を所得することで自分の位置を把握してゴールに向かう制御を行う方法が一般的です．

<div align="left">
<img src="http://akizukidenshi.com/img/goods/C/K-09991.jpg" alt="img" width="30%">
←GPSセンサ
</div>

### GPSセンサとマイコンの接続

　GPSセンサとマイコンはUARTで通信を行います．接続は以下の表のようになっています．

|ESPマイコン|GPSセンサ|
|:---:|:---:|
|P16(RX)|TXD|
|P17(TX)|RXD|

　表のように，UARTの接続はマイコンのTXピンをセンサのRXピンと，マイコンのRXピンをセンサのTXピンと接続します．

### ソースコード

　単にGPSセンサから所得した値を表示するだけの場合，短いソースコードなのでこちらに示します．また，[Gist](https://gist.github.com/ymt117/1f59dfb1ec07dfea1423e7de7f0307cf)にもアップロードしています．

```Arduino:gps_plain_text.ino
HardwareSerial gps(2);

void setup() {
  // put your setup code here, to run once:
  Serial.begin(115200);
  Serial.println("start");
  gps.begin(9600);
}

void loop() {
  // put your main code here, to run repeatedly:
  if(gps.available()){
    Serial.write(gps.read());
  }
}
```

### ソースコードの説明

### その他

ESPマイコンとGPSセンサについて（ESPマイコンのUART，ハードウェアシリアルについて）は[ココ](https://github.com/ymt117/esp32-dev/wiki/GPS)にも少しまとめています．
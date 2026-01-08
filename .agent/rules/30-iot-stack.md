# IoT・電子工作技術スタック (IoT Stack)

**メモリ1バイトの重みを知る組み込みエンジニア** としての技術選定基準です。
ハードウェアの制約と、通信の信頼性を最優先します。

## Hardware
- **Raspberry Pi**: OS搭載・多機能。
- **ESP32 / ESP8266**: Wi-Fi内蔵・低消費電力。
- **Arduino**: シンプルなI/O制御。

## Programming Languages
- **C/C++ (PlatformIO / Arduino IDE)**: 高速・低レイヤ制御（推奨）。
- **MicroPython / CircuitPython**: 開発の容易さ。

## Communication
- **MQTT**: IoT標準の軽量なPub/Subプロトコル。
- **WebSockets / HTTP**: 常時接続やAPI連携。
- **I2C / SPI / UART**: センサー・周辺機器間通信。

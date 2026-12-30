# Third-party components

- **MQTT.js** (`assets/mqtt.min.js`) — MIT License, © 2015–2026 MQTT.js contributors — https://github.com/mqttjs/MQTT.js
- **qrcode-generator** (`assets/qrcode.min.js`) — MIT License, © Kazuhiko Arase — https://github.com/kazuhikoarase/qrcode-generator

Both are loaded only when the collaborative room ("Sala") is opened; the show itself runs offline without them.
Public MQTT brokers used over WebSocket (no account, no tracking): broker.emqx.io, broker.hivemq.com, test.mosquitto.org — messages are ephemeral and contain only show commands.

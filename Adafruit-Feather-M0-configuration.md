## Wiring
Connect the pins `io1` (top right when usb port on the bottom) and `6` (fourth down from the top left).

## IDE configuration (Arduino)

First add the board:

- Go to `File > Preferences`
- In the field `Additional Boards Manager URLs`, add this URL: `https://adafruit.github.io/arduino-board-index/package_adafruit_index.json`
- In the board manager, add `Adafruit SAMD Boards`

Make sure the board is correctly configured by [uploading a `blinky` project](https://learn.adafruit.com/adafruit-feather-m0-basic-proto/using-with-arduino-ide):
```C
void setup() {
  pinMode(13, OUTPUT); // Embedded LED
}
void loop() {
  digitalWrite(13, HIGH);
  delay(1000);
  digitalWrite(13, LOW);
  delay(1000);
}
```

Make sure the correct LoRaWAN library is installed by going to `Tools > Manage Libraries...` and checking that `MCCI LoRaWAN LMIC library` is installed.


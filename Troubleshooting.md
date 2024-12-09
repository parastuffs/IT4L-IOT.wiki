## My board says `Error 20` and fails transmitting payloads
- Try to press the `Reset` button on the Feather M0 board (next to the USB port).
- Try reprogramming the board.
- If you're using a Feather M0, check that pins `io1` (top right when usb port on the bottom) and `6` (fourth down from the top left) are connected together.
- Check that your [DEVEUI and APPKEY are correct](https://github.com/parastuffs/IT4L-IOT/wiki/Adafruit-Feather-M0-configuration#basic-program-connecting-to-ttn).
- Check that you [configured the library to the correct frequency plan](https://github.com/parastuffs/IT4L-IOT/wiki/Adafruit-Feather-M0-configuration#library-configuration).
- Check that you don't have conflicting delays in your main loop. For example, this is problematic:
```C
void BADloop() {
  if (millis() - acc_timer > taskDelay) {
    buildPayload();
  }
  functionThatDoesStuff();
  delay(1000); // This delay prevents the board to send the info in time.
}

void Betterloop() {
  if (millis() - acc_timer > taskDelay) {
    buildPayload();
    functionThatDoesStuff();
  }
}
```

## `SoftwareSerial.h` is not working on my Feather M0
This library does not exist for the Feather M0.
You're probably trying to establish a serial connection between your board and a sensor (such as a GPS).
You can create another serial connection without relying on an external library, like in [this code snippet](https://gist.github.com/jenschr/66fb68ce94a02e60852436802cf1f0f9).

## My sensor does not send the correct value to the micro-controller
If you are using an analogue input, check that the input actually works correctly. You can easily test it using a three-pins potentiometer: left pin on ground, right pin on voltage supply and middle pin connected to the analogue input to create a voltage divider.

## My IDE sees the board, but it can't upload my code
Try with another USB cable.

## I get an error `downlink queue capacity exceeded` in TTN
You're sending too much data down your MQTT connection. You can clear the queue using the [TTN cli tool](https://www.thethingsindustries.com/docs/the-things-stack/interact/cli/).
- Download it or install it.
- Set the correct server: `./ttn-lw-cli use eu1.cloud.thethings.network`
- Log in: `./ttn-lw-cli login`
- Clear the queue: `./ttn-lw-cli end-devices downlink clear <application-name> <device-name>`, where `<application-name>` is the unique ID to your application (eg. `healthstrap-team-f`), and `<device-name>` is the unique ID of your device (eg. `lora-device`).

## The board is recognised, but I can't upload any code
Try double-cliking on the reset button (on the board). The red LED next to the USB port should start blinking slowly. Once it does, try uploading your code again.
## LED Candles

I bought a load of these remote control battery-powered LED candles: https://www.amazon.co.uk/dp/B07KJGZ3FN

They are activated via an infrared remote control, and I captured the following control codes using the [Arduino-IRremote](https://github.com/Arduino-IRremote/Arduino-IRremote) library, running the following sketch:
```
#include <IRremote.hpp>
#define IR_RECEIVE_PIN 23

void setup() {
  Serial.begin(115200); // // Establish serial communication
  IrReceiver.begin(IR_RECEIVE_PIN, ENABLE_LED_FEEDBACK); // Start the receiver
}

void loop() {
  if (IrReceiver.decode()) {
      Serial.println(IrReceiver.decodedIRData.decodedRawData, HEX); // Print "old" raw data
      IrReceiver.printIRResultShort(&Serial); // Print complete received data in one line
      IrReceiver.printIRSendUsage(&Serial);   // Print the statement required to send this data
      IrReceiver.resume(); // Enable receiving of the next value
  }
}
```

This reveals that the candles use the RC5 protocol, which inverts a toggle bit each time a new key is pressed (to distinguish between a long held key press and a double key press). The "command" itself is just the second byte:

| Key | Code | Function | Example Send Code |
| --- | --- | --- | --- |
| ON1 | 0x1009/0x1809 | Turn on, flickering | `IrSender.sendRC5(0x0, 0x9, <numberOfRepeats>);` |
| ON2 | 0x1001/0x1801 | Turn on, solid | `IrSender.sendRC5(0x0, 0x1, <numberOfRepeats>);` |
| - | 0x100A/0x180A | Dim brightness | `IrSender.sendRC5(0x0, 0xA, <numberOfRepeats>);` |
| + | 0x100B/0x180B | Increase brightness | `IrSender.sendRC5(0x0, 0xB, <numberOfRepeats>);` |
| SL | 0x100C/0x180C | Slow flicker speed | `IrSender.sendRC5(0x0, 0xC, <numberOfRepeats>);` |
| FL | 0x1002/0x1802 | Fast flicker speed | `IrSender.sendRC5(0x0, 0x2, <numberOfRepeats>);` |
| OFF | 0x1008/0x1808 | Turn off | `IrSender.sendRC5(0x0, 0x8, <numberOfRepeats>);` |

Another batch I bought were a [different style](https://www.aliexpress.com/item/1005007570480257.html) and use the NEC code (32bits, LSB first), as follows: 

| Key | Code | Function | Example Send Code |
| --- | --- | --- | --- |
| ON | 0x00 | Turn on | `IrSender.sendNEC(0x0, 0x0, <numberOfRepeats>);` |
| OFF | 0x2 | Turn off | `IrSender.sendNEC(0x0, 0x2, <numberOfRepeats>);` |
| 4H | 0x4 | 4h Timer | `IrSender.sendNEC(0x0, 0x4, <numberOfRepeats>);` |
| 6H | 0x6 | 6h Timer | `IrSender.sendNEC(0x0, 0x6, <numberOfRepeats>);` |
| FLF | 0x8 | Flicker Fast | `IrSender.sendNEC(0x0, 0x8, <numberOfRepeats>);` |
| Light | 0xA | Solid Light | `IrSender.sendNEC(0x0, 0xA, <numberOfRepeats>);` |
| SL | 0xC | Slow Flicker | `IrSender.sendNEC(0x0, 0xC, <numberOfRepeats>);` |
| FL | 0xE | Fast Flicker| `IrSender.sendNEC(0x0, 0xE, <numberOfRepeats>);` |
| - | 0x10 | Dim | `IrSender.sendNEC(0x0, 0x10, <numberOfRepeats>);` |
| + | 0x12 | Brighten | `IrSender.sendNEC(0x0, 0x12, <numberOfRepeats>);` |


## Media Player

I bought this HD Media player: https://www.aliexpress.com/item/1005005466364633.html

Using the same code as with the candles, I decoded the signals from the IR remote as follows:

| Key | Example Send Code |
| --- | --- |
| Power | IrSender.sendNEC(0x80, 0x51, <numberOfRepeats>); |
| Mute | IrSender.sendNEC(0x80, 0x4D, <numberOfRepeats>); |
| Red (Movie) | IrSender.sendNEC(0x80, 0x9, <numberOfRepeats>); |
| Green ( Music) | IrSender.sendNEC(0x80, 0x11, <numberOfRepeats>); |
| Yellow (Vol+) | IrSender.sendNEC(0x80, 0x54, <numberOfRepeats>); |
| Blue (Vol-) | IrSender.sendNEC(0x80, 0x4F, <numberOfRepeats>); |
| Home | IrSender.sendNEC(0x80, 0x56, <numberOfRepeats>); |
| End | IrSender.sendNEC(0x80, 0xBD, <numberOfRepeats>); |
| Fwd | IrSender.sendNEC(0x80, 0xBB, <numberOfRepeats>); |
| Bck | IrSender.sendNEC(0x80, 0x4E, <numberOfRepeats>); |
| MouseClick | IrSender.sendNEC(0x80, 0x53, <numberOfRepeats>); |
| Return | IrSender.sendNEC(0x80, 0x1B, <numberOfRepeats>); |
| Up | IrSender.sendNEC(0x80, 0x26, <numberOfRepeats>); |
| Left | IrSender.sendNEC(0x80, 0x25, <numberOfRepeats>); |
| Right | IrSender.sendNEC(0x80, 0x27, <numberOfRepeats>); |
| Down | IrSender.sendNEC(0x80, 0x28, <numberOfRepeats>); |
| OK | IrSender.sendNEC(0x80, 0xD, <numberOfRepeats>); |
| Play | IrSender.sendNEC(0x80, 0x49, <numberOfRepeats>); |
| Function | IrSender.sendNEC(0x80, 0x52, <numberOfRepeats>); |
| 0 | IrSender.sendNEC(0x80, 0x30, <numberOfRepeats>); |
| 1 | IrSender.sendNEC(0x80, 0x31, <numberOfRepeats>); |
| 2 | IrSender.sendNEC(0x80, 0x32, <numberOfRepeats>); |
| 3 | IrSender.sendNEC(0x80, 0x33, <numberOfRepeats>); |
| 4 | IrSender.sendNEC(0x80, 0x34, <numberOfRepeats>); |
| 5 | IrSender.sendNEC(0x80, 0x35, <numberOfRepeats>); |
| 6 | IrSender.sendNEC(0x80, 0x36, <numberOfRepeats>); |
| 7 | IrSender.sendNEC(0x80, 0x37, <numberOfRepeats>); |
| 8 | IrSender.sendNEC(0x80, 0x38, <numberOfRepeats>); |
| 9 | IrSender.sendNEC(0x80, 0x39, <numberOfRepeats>); |
| 1/A/a | IrSender.sendNEC(0x80, 0x58, <numberOfRepeats>); | 
| Del | IrSender.sendNEC(0x80, 0x44, <numberOfRepeats>); |


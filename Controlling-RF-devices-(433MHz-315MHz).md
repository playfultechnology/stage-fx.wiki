I have a generic "500W LED fog machine", like this one: https://www.amazon.co.uk/Wireless-DELIBANG-Capacity-Continuous-Halloween/dp/B09PG3VMFS

It comes with a wired trigger (that plugs into a 3-pin socket that _looks _like DMX, but IS NOT. It is in fact a simple inline switch in the 240V supply line - DO NOT ATTEMPT TO WIRE TO A DMX INTERFACE). It also comes with a small remote keyfob, which allows you to activate/deactivate the fog once preheated.

I wanted to make the fog machine be able to be operated by a remote, programmable interface (e.g. Node-RED, QLC+ etc.), which gave me two options - either hack into the switch, or else clone the commands sent by the keyfob. Taking the path of least destruction, I decided to clone the fob.

## Capturing the RF codes

I attached a 315MHz Receiver module to an Arduino:

![Arduino 315MHz Receiver Wiring Diagram](https://raw.githubusercontent.com/playfultechnology/stage-fx/refs/heads/main/Images/Arduino_RF_Rx_circuit.jpg)

Using the RCSwitch library, I grabbed the two codes sent by the fob:

```
#include <RCSwitch.h>

RCSwitch mySwitch = RCSwitch();

void setup() {
  Serial.begin(115200);
  Serial.println(__FILE__ __DATE__);
  mySwitch.enableReceive(digitalPinToInterrupt(2));  
}

void loop() {
  if (mySwitch.available()) {
    Serial.print("Received ");
    Serial.print( mySwitch.getReceivedValue() );
    Serial.print(" / ");
    Serial.print( mySwitch.getReceivedBitlength() );
    Serial.print("bit ");
    Serial.print("Protocol: ");
    Serial.println( mySwitch.getReceivedProtocol() );
    mySwitch.resetAvailable();
  }
}
```
Which yields the following results:
Bit Length 24 bit, Protocol 1, Unlock: 4543756, Lock: 4543792


## Re-transmitting the RF codes

So, then I attached a transmitter and created a function that just toggled between the two states:

![Arduino 315MHz Transmitter Wiring Diagram](https://raw.githubusercontent.com/playfultechnology/stage-fx/refs/heads/main/Images/Arduino_RF_Tx_circuit.jpg)


```
#include <RCSwitch.h>

RCSwitch mySwitch = RCSwitch();

void setup() {
  // Transmitter is connected to Arduino Pin #10  
  mySwitch.enableTransmit(10);  
}

void loop() {
  mySwitch.send(4543756, 24);
  delay(1000);  
  mySwitch.send(4543792, 24);
  delay(1000);  
}
```

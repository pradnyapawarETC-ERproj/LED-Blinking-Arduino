# LED-Blinking-Arduino
LED blinking project using Arduino Uno and Embedded C programming.

# LED Blinking Using Arduino Uno

## Project Overview
This project demonstrates LED blinking using Arduino Uno. The LED turns ON and OFF continuously at a one-second interval using Embedded C programming.

## Components Used
- Arduino Uno
- LED
- 110Ω resistor (if this is the resistor used in your actual circuit)
- Breadboard
- Jumper wires
- USB cable

## Circuit Diagram

![LED Blinking Circuit](LED_Circuit.png.png)

## Arduino Code

```cpp
void setup() {
  pinMode(13, OUTPUT);
}

void loop() {
  digitalWrite(13, HIGH);
  delay(1000);

  digitalWrite(13, LOW);
  delay(1000);
}
```

## Working Principle
1. Arduino configures digital pin 13 as OUTPUT.
2. HIGH signal turns ON the LED.
3. LOW signal turns OFF the LED.
4. A delay of 1000 milliseconds is provided between each operation.
5. The process repeats continuously.

## Project Demonstration

[▶ Watch LED Blinking Working Video]([Video/LED_Blinking_Demo.mp4](https://drive.google.com/file/d/1g3--_cTovGBmb7Djl0YLzUyXrLSTtivH/view?usp=sharing))

## Applications
- Learning basic microcontroller programming
- Understanding digital output operations
- Understanding GPIO control
- Basic electronics experiments

## Skills Learned
- Arduino Programming
- Embedded C
- GPIO Configuration
- Digital Output Control
- Basic Circuit Connections

## Author
Electronics and Telecommunication Engineering Student

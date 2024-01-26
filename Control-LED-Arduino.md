# Example code for control LED
To control the RGB LED, you can configure the color using either the HEX code or the HTML color name by referencing <a href="https://htmlcolorcodes.com/color-names">Here</a>

### Example code for control RUN LED

```C++
#include <CT_LITEONE.h>

CT_LITEONE ct_liteone;                // Create instance of class

void setup() {
  ct_liteone.ledBegin();              // Initial instance to control LED
}

void loop() {
  ct_liteone.runLED(COLORS::Red);     // Set LED to show Red color by HTML color name
  delay(1000);                        // Wait 1 second
  ct_liteone.runLED(COLORS::Green);   // Set LED to show Green color by HTML color name
  delay(1000);
  ct_liteone.runLED(COLORS::Blue);    // Set LED to show Blue color by HTML color name
  delay(1000);
  ct_liteone.runLED(COLORS::White);   // Set LED to show White color by HTML color name
  delay(1000);
  ct_liteone.runLED(COLORS::Black);   // Set LED to show Black color by HTML color name
  delay(1000);
  ct_liteone.runLED(0xff0000);        // Set LED to show Red color by color code
  delay(1000);
  ct_liteone.runLED(0x00ff00);        // Set LED to show Green color by color code
  delay(1000);
  ct_liteone.runLED(0x0000ff);        // Set LED to show Blue color by color code
  delay(1000);
  ct_liteone.runLED(0xffffff);        // Set LED to show White color by color code
  delay(1000);
  ct_liteone.runLED(0x000000);        // Set LED to show Black color by color code
  delay(1000);
}
```

<p align="center">
  <b>Example control RUN LED</b><br><br>
  <img width="200" src="https://raw.githubusercontent.com/wirelesscrafters/.github/main/images/devices/lite_one/Liteone_run_led_blink.gif" alt="runLED" />
</p>

<br>

### Example code for control STATUS LED

```C++
#include <CT_LITEONE.h>

CT_LITEONE ct_liteone;                   // Create instance of class

void setup() {
  ct_liteone.ledBegin();                 // Initial instance to control LED
}

void loop() {
  ct_liteone.statusLED(COLORS::Red);     // Set LED to show Red color by HTML color name
  delay(1000);                           // Wait 1 second
  ct_liteone.statusLED(COLORS::Green);   // Set LED to show Green color by HTML color name
  delay(1000);
  ct_liteone.statusLED(COLORS::Blue);    // Set LED to show Blue color by HTML color name
  delay(1000);
  ct_liteone.statusLED(COLORS::White);   // Set LED to show White color by HTML color name
  delay(1000);
  ct_liteone.statusLED(COLORS::Black);   // Set LED to show Black color by HTML color name
  delay(1000);
  ct_liteone.statusLED(0xff0000);        // Set LED to show Red color by color code
  delay(1000);
  ct_liteone.statusLED(0x00ff00);        // Set LED to show Green color by color code
  delay(1000);
  ct_liteone.statusLED(0x0000ff);        // Set LED to show Blue color by color code
  delay(1000);
  ct_liteone.statusLED(0xffffff);        // Set LED to show White color by color code
  delay(1000);
  ct_liteone.statusLED(0x000000);        // Set LED to show Black color by color code
  delay(1000);
}
```

<p align="center">
  <b>Example control STATUS LED</b><br><br>
  <img width="200" src="https://raw.githubusercontent.com/wirelesscrafters/.github/main/images/devices/lite_one/Liteone_status_led_blink.gif" alt="statusLED" />
</p>

<br>

### Example code for control two LED with loop

To control the two LEDs in a loop, the run LED has index 0, and the status LED has index 1.

```C++
#include <CT_LITEONE.h>

CT_LITEONE ct_liteone;                // Create instance of class

void setup() {
  ct_liteone.ledBegin();              // Initial instance to control LED
}

void loop() {
  for(int led_number = 0; led_number <= 1; led_number++) {
    ct_liteone.controlLED(led_number, COLORS::Red);            // Set RED color by HTML color name
    delay(1000);                                               // wait for a second
  }

  int led_number = 0;
  while(led_number <= 1) {
    ct_liteone.controlLED(led_number, 0x000000);               // Set BLACK color by color code
    led_number++;                                              // Increment led_number value 1
    delay(1000);                                               // wait for a second
  }
}
```

<p align="center">
  <b>Example control LED by loop</b><br><br>
  <img width="200" src="https://raw.githubusercontent.com/wirelesscrafters/.github/main/images/devices/lite_one/Liteone_loop_led_blink.gif" alt="loopLED" />
</p>
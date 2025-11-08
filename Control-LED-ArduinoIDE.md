<p style="text-align: right;font-style: italic;">Last update 2025 Nov 8</p>

# Example code for control LED

### Requirement
| Library      | Version |
| ----------- | ----------- |
| Arduino IDE | 1.8.19 / 2.3.6 |
| esp32   | 3.3.3 or more     |
| Adafruit_NeoPixel | 1.12.0 or more |

### Pin reference
```txt
LED_PIN 38
```

### Example code for control LED

```C++
#include <Adafruit_NeoPixel.h>

#define LED_PIN 38

Adafruit_NeoPixel led = Adafruit_NeoPixel(1, LED_PIN, NEO_GRB + NEO_KHZ800);

void setup() {
  led.begin();
  led.show(); // Initialize all pixels to 'off'
}

void setLEDRed() {
  int ledRed = 255;
  int ledGreen = 0;
  int ledBlue = 0;
  led.setPixelColor(0, led.Color(ledRed, ledGreen, ledBlue));
  led.show();
}

void setLEDGreen() {
  int ledRed = 0;
  int ledGreen = 255;
  int ledBlue = 0;
  led.setPixelColor(0, led.Color(ledRed, ledGreen, ledBlue));
  led.show();
}

void setLEDBlue() {
  int ledRed = 0;
  int ledGreen = 0;
  int ledBlue = 255;
  led.setPixelColor(0, led.Color(ledRed, ledGreen, ledBlue));
  led.show();
}

void setLEDOff() {
  int ledRed = 0;
  int ledGreen = 0;
  int ledBlue = 0;
  led.setPixelColor(0, led.Color(ledRed, ledGreen, ledBlue));
  led.show();
}

void loop() {
  setLEDRed();
  delay(1000);
  setLEDGreen();
  delay(1000);
  setLEDBlue();
  delay(1000);
  setLEDOff();
  delay(1000);
}
```

<p align="center">
  <b>Example control LED</b><br><br>
  <img width="200" src="https://raw.githubusercontent.com/wirelesscrafters/.github/main/images/devices/lite_one/Liteone_led_blink.gif" alt="controlLED" />
</p>


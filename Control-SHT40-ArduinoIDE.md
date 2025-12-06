<h6 align="right"><i>Last update 2025 Nov 15</i></h6>

# Example code for control SHT40 sensor print to serial debug

### Requirement
| Library      | Version |
| ----------- | ----------- |
| Arduino IDE | 1.8.19 / 2.3.6 |
| esp32   | 3.3.3 or more |
| Adafruit_SHT4x | 1.0.5 or more |

### Pin reference
```txt
I2C1_SDA 8
I2C1_SCL 9
```

### Example code for control SHT40 sensor print to serial debug

```C++
#include <Wire.h>
#include <Adafruit_SHT4x.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define SCREEN_ADDRESS 0x3C
#define OLED_RESET     -1
#define I2C1_SDA 8
#define I2C1_SCL 9

Adafruit_SHT4x sht4 = Adafruit_SHT4x();

void setup() {
  Serial.begin(115200);
  Wire.begin(I2C1_SDA, I2C1_SCL);

  Serial.println("Adafruit SHT4x test");
  if (!sht4.begin(&Wire)) 
  {
    Serial.println("Couldn't find SHT4x");
    while (1) delay(1);
  }
  Serial.println("Found SHT4x sensor");

  // You can have 3 different precisions, higher precision takes longer
  sht4.setPrecision(SHT4X_HIGH_PRECISION);

  // You can have 6 different heater settings
  sht4.setHeater(SHT4X_NO_HEATER);
}
 
void loop() 
{
  sensors_event_t humidity, temp;

  sht4.getEvent(&humidity, &temp);// populate temp and humidity objects with fresh data

  Serial.print("Temperature: "); 
  Serial.print(temp.temperature); 
  Serial.println(" C");
  Serial.print("Humidity: "); 
  Serial.print(humidity.relative_humidity); 
  Serial.println("% rH");

  delay(1000);
}
```

<p align="center">
  <b>Example control SHT40 sensor print to serial debug</b><br><br>
  <img width="200" src="https://raw.githubusercontent.com/wirelesscrafters/.github/main/images/devices/lite_one/Liteone_sht40_serial.png" alt="sht40Serial" />
</p>

<hr>

### Example code for control SHT40 sensor show on OLED display

### Requirement
| Library      | Version |
| ----------- | ----------- |
| Arduino IDE | 1.8.19 / 2.3.6 |
| esp32   | 3.3.3 or more     |
| Adafruit_GFX | 1.11.9 or more |
| Adafruit_SSD1306 | 2.5.9 or more |
| Adafruit_SHT4x | 1.0.5 or more |

### Pin reference
```txt
I2C1_SDA 8
I2C1_SCL 9
```

```C++
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include <Adafruit_SHT4x.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define SCREEN_ADDRESS 0x3C
#define OLED_RESET     -1
#define I2C1_SDA 8
#define I2C1_SCL 9

Adafruit_SHT4x sht4 = Adafruit_SHT4x();
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);

bool haveDisplay;

void setup() {
  Serial.begin(115200);
  Wire.begin(I2C1_SDA, I2C1_SCL);

  if(!display.begin(SSD1306_SWITCHCAPVCC, SCREEN_ADDRESS)) {
    Serial.println("SSD1306 allocation failed");
    haveDisplay = false;
  }
  haveDisplay = true;
 
  // Clear the buffer.
  if(haveDisplay) {
    display.clearDisplay();
    display.setTextSize(1);
    display.setTextColor(SSD1306_WHITE);
    display.setCursor(0, 0);
  }

  Serial.println("Adafruit SHT4x test");
  if (!sht4.begin(&Wire)) 
  {
    Serial.println("Couldn't find SHT4x");
    if(haveDisplay)
      display.println("Couldn't find SHT4x");
      display.display();
    while (1) delay(1);
  }
  Serial.println("Found SHT4x sensor");
  if(haveDisplay) {
    display.println("Found SHT4x sensor");
    display.display();
  }

  // You can have 3 different precisions, higher precision takes longer
  sht4.setPrecision(SHT4X_HIGH_PRECISION);

  // You can have 6 different heater settings
  sht4.setHeater(SHT4X_NO_HEATER);
}
 
void loop() 
{
  sensors_event_t humidity, temp;

  sht4.getEvent(&humidity, &temp);// populate temp and humidity objects with fresh data

  display.clearDisplay();
  display.setTextSize(2);
  display.setTextColor(SSD1306_WHITE);
  display.setCursor(0, 0);
  display.println("SHT40"); 
  display.setTextSize(1);
  display.print("Temperature: "); 
  display.print(temp.temperature); 
  display.println(" C");
  display.print("Humidity: "); 
  display.print(humidity.relative_humidity); 
  display.println("% rH");

  display.display();


  delay(1000);
}
```

<p align="center">
  <b>Example control SHT40 sensor show on OLED display</b><br><br>
  <img width="200" src="https://raw.githubusercontent.com/wirelesscrafters/.github/main/images/devices/lite_one/Liteone_sht40_display.png" alt="sht40Display" />
</p>
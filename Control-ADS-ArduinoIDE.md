<h6 align="right"><i>Last update 2025 Nov 15</i></h6>

# Example code for control ADS sensor read 4-20mA to serial

### Requirement
| Library      | Version |
| ----------- | ----------- |
| Arduino IDE | 1.8.19 / 2.3.6 |
| esp32   | 3.3.3 or more |
| Adafruit_ADS1X15 | 2.4.2 or more |

### Pin reference
```txt
I2C2_SDA 2
I2C2_SCL 1
```

### Example code for control ADS sensor read 4-20mA to serial

```C++
#include <Wire.h>
#include <Adafruit_ADS1X15.h>

#define I2C2_SDA 2
#define I2C2_SCL 1

Adafruit_ADS1115 ads;
 
const float Rshunt = 150.0f; // ohms

void setup(void)
{
  Serial.begin(115200);
  Wire.begin(I2C2_SDA, I2C2_SCL);
  
  if (!ads.begin(ADS1115_ADDRESS, &Wire)) {
    Serial.println("Failed to initialize ADS.");
    while (1);
  }

  ads.setGain(GAIN_ONE);
  ads.setDataRate(RATE_ADS1115_128SPS);
}
 
void loop(void)
{
  int16_t raw = ads.readADC_SingleEnded(0);

  // With GAIN_ONE, LSB ~125uV (4.096V / 32768)
  float volts = ads.computeVolts(raw);
  float current_mA = (volts / Rshunt) * 1000.0f;
  float percent = (current_mA - 4.0f) / (20.0f - 4.0f) * 100.0f; // 4-20 mA -> 0-100%

  Serial.print("Raw: "); Serial.print(raw);
  Serial.print("  V: "); Serial.print(volts, 4);
  Serial.print("  I: "); Serial.print(current_mA, 3); Serial.print(" mA");
  Serial.print("  %: "); Serial.println(percent, 1);

  delay(200);
}
```

<p align="center">
  <b>Example control SHT40 sensor print to serial debug</b><br><br>
  <img width="200" src="https://raw.githubusercontent.com/wirelesscrafters/.github/main/images/devices/lite_one/Liteone_sht40_serial.png" alt="adsSerial" />
</p>

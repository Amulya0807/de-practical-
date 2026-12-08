<div align="center">

# ⚡ IoT & Embedded Systems Lab Practicals
### 🎓 Digital Electronics & Interfacing — 1st Year B.Tech (AI)

![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=Arduino&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Practicals](https://img.shields.io/badge/Practicals-11-brightgreen?style=for-the-badge)

*Collection of source code, circuit connections, and expected outputs for Arduino UNO and ESP32 lab experiments.*

</div>

---

## 👩‍🎓 Student Details

| Field | Details |
| :--- | :--- |
| **👤 Name** | **Amulya** |
| **🆔 Roll No.** | **76** |
| **🏫 Institution** | School of Artificial Intelligence, MIT-ADT University, Pune |
| **📚 Course** | FY B.Tech — Artificial Intelligence |

---

## 📑 Index of Practicals

| # | Practical Title | Hardware / Module | Jump |
| :-: | :--- | :--- | :-: |
| 01 | LED Blinking using Arduino UNO | Arduino UNO, LED | [View](#-1-led-blinking-using-arduino-uno) |
| 02 | RGB LED Blinking | Arduino UNO, RGB / 3 LEDs | [View](#-2-rgb-led-blinking) |
| 03 | Interface Switch to Control LED | Push Button, LED | [View](#-3-interface-switch-to-control-led) |
| 04 | Interface Potentiometer to Read Analog Value | Potentiometer (ADC) | [View](#-4-interface-potentiometer-to-read-analog-value) |
| 05 | Interface Ultrasonic Sensor | 3-Pin Ultrasonic (PING) | [View](#-5-interface-ultrasonic-sensor) |
| 06 | Interface 16x2 LCD with 4-bit Data | 16x2 Alphanumeric LCD | [View](#-6-interface-16x2-lcd-with-4-bit-data) |
| 07 | TMP36 - Temperature Analog Read | TMP36 Sensor, Alert LED | [View](#-7-tmp36---temperature-analog-read) |
| 08 | MAX7219 4-in-1 LED Dot Matrix | MAX7219 (8x32 SPI) | [View](#-8-max7219-4-in-1-led-dot-matrix) |
| 09 | 0.96 inch OLED Display | SSD1306 I2C OLED | [View](#-9-096-inch-oled-display) |
| 10 | MPU6050 Accel-Gyro (X, Y, Z) | MPU6050 6-Axis IMU | [View](#-10-mpu6050-accel-gyro-to-display-x-y-and-z) |
| 11 | LED Blinking using ESP32 | ESP32 DevKit (GPIO2) | [View](#-11-led-blinking-using-esp32) |

---

## 💡 1. LED Blinking using Arduino UNO

> **🎯 Objective:** Interface a single LED with an Arduino UNO and blink it continuously at a 1-second interval.

### 🔌 Circuit Connections

| Component Pin | Arduino Pin | Notes |
| :--- | :--- | :--- |
| LED Anode (`+`) | Digital Pin `8` | Connect through a `220Ω` resistor |
| LED Cathode (`-`) | `GND` | Ground |

### 💻 Code

```cpp
void setup() {
  pinMode(8, OUTPUT);
}

void loop() {
  digitalWrite(8, HIGH);
  delay(1000);
  digitalWrite(8, LOW);
  delay(1000);
}
```

### 📊 Output
The LED connected to Pin `8` turns ON for 1 second and OFF for 1 second repeatedly.

---

## 🚦 2. RGB LED Blinking

> **🎯 Objective:** Cycle through Red, Yellow, and Green LEDs sequentially.

### 🔌 Circuit Connections

| LED | Anode (`+`) Pin | Cathode (`-`) Pin |
| :--- | :--- | :--- |
| 🔴 Red LED | Digital Pin `13` | Digital Pin `10` |
| 🟡 Yellow LED | Digital Pin `12` | Digital Pin `9` |
| 🟢 Green LED | Digital Pin `11` | Digital Pin `8` |

*Use suitable series resistors for the LEDs.*

### 💻 Code

```cpp
const int redPin = 13;
const int yellowPin = 12;
const int greenPin = 11;

const int redGnd = 10;
const int yellowGnd = 9;
const int greenGnd = 8;

void setup() {
  pinMode(redPin, OUTPUT);
  pinMode(yellowPin, OUTPUT);
  pinMode(greenPin, OUTPUT);

  pinMode(redGnd, OUTPUT);
  pinMode(yellowGnd, OUTPUT);
  pinMode(greenGnd, OUTPUT);

  digitalWrite(redGnd, LOW);
  digitalWrite(yellowGnd, LOW);
  digitalWrite(greenGnd, LOW);
}

void loop() {
  digitalWrite(redPin, HIGH);
  delay(500);
  digitalWrite(redPin, LOW);

  digitalWrite(yellowPin, HIGH);
  delay(500);
  digitalWrite(yellowPin, LOW);

  digitalWrite(greenPin, HIGH);
  delay(500);
  digitalWrite(greenPin, LOW);
}
```

### 📊 Output
Red, Yellow, and Green LEDs glow one after another for 500 milliseconds each in a continuous loop.

---

## 🔘 3. Interface Switch to Control LED

> **🎯 Objective:** Control an LED using a push-button switch and Arduino's internal pull-up resistor.

### 🔌 Circuit Connections

| Component | Connection |
| :--- | :--- |
| Push Button (Terminal 1) | Digital Pin `2` |
| Push Button (Opposite Terminal) | `GND` |
| LED | Built-in LED on Pin `13` (or external LED on Pin `13`) |

### 💻 Code

```cpp
const int buttonPin = 2;
const int ledPin = 13;

void setup() {
  pinMode(ledPin, OUTPUT);
  pinMode(buttonPin, INPUT_PULLUP);
}

void loop() {
  int buttonState = digitalRead(buttonPin);

  // LOW means the button is pressed
  if (buttonState == LOW) {
    digitalWrite(ledPin, HIGH);
  } else {
    digitalWrite(ledPin, LOW);
  }
}
```

### 📊 Output
- **Button Pressed (`LOW`):** LED turns ON.
- **Button Released (`HIGH`):** LED turns OFF.

---

## 🎛️ 4. Interface Potentiometer to Read Analog Value

> **🎯 Objective:** Read analog voltage from a potentiometer using Arduino's 10-bit ADC and display the value on the Serial Monitor.

### 🔌 Circuit Connections

| Potentiometer Pin | Arduino Pin |
| :--- | :--- |
| Left Pin | `5V` |
| Middle Pin (Wiper) | Analog Pin `A0` |
| Right Pin | `GND` |

### 💻 Code

```cpp
void setup() {
  Serial.begin(9600);
}

void loop() {
  int sensorValue = analogRead(A0);
  Serial.print("ADC Value: ");
  Serial.println(sensorValue);
  delay(500);
}
```

### 📊 Output
Rotating the potentiometer prints values from `0` (0V) to `1023` (approximately 5V) on the Serial Monitor.

```text
ADC Value: 0
ADC Value: 512
ADC Value: 1023
```

---

## 📡 5. Interface Ultrasonic Sensor

> **🎯 Objective:** Measure the distance to an obstacle in inches and centimeters using a 3-pin ultrasonic distance sensor (`PING)))`).

### 🔌 Circuit Connections

| Sensor Pin | Arduino Pin |
| :--- | :--- |
| `VCC / 5V` | `5V` |
| `GND` | `GND` |
| `SIG` (Signal) | Digital Pin `7` |

### 💻 Code

```cpp
const int pingPin = 7;

void setup() {
  Serial.begin(9600);
}

void loop() {
  long duration, inches, cm;

  pinMode(pingPin, OUTPUT);
  digitalWrite(pingPin, LOW);
  delayMicroseconds(2);
  digitalWrite(pingPin, HIGH);
  delayMicroseconds(5);
  digitalWrite(pingPin, LOW);

  pinMode(pingPin, INPUT);
  duration = pulseIn(pingPin, HIGH);

  inches = microsecondsToInches(duration);
  cm = microsecondsToCentimeters(duration);

  Serial.print(inches);
  Serial.print("in, ");
  Serial.print(cm);
  Serial.println("cm");

  delay(100);
}

long microsecondsToInches(long microseconds) {
  return microseconds / 74 / 2;
}

long microsecondsToCentimeters(long microseconds) {
  return microseconds / 29 / 2;
}
```

### 📊 Output
The Serial Monitor continuously displays the measured distance.

```text
12in, 30cm
8in, 20cm
```

---

## 📟 6. Interface 16x2 LCD with 4-bit Data

> **🎯 Objective:** Interface a 16x2 alphanumeric LCD in 4-bit mode and display student name and roll number.

### 🔌 Circuit Connections

| LCD Pin | Arduino Pin |
| :--- | :--- |
| `RS` | Digital Pin `12` |
| `Enable (E)` | Digital Pin `11` |
| `D4` | Digital Pin `5` |
| `D5` | Digital Pin `4` |
| `D6` | Digital Pin `3` |
| `D7` | Digital Pin `2` |
| `R/W` and `VSS` | `GND` |
| `VDD` | `5V` |
| `V0` (Contrast) | `GND` or middle pin of a `10kΩ` potentiometer |

### 💻 Code

```cpp
#include <LiquidCrystal.h>

LiquidCrystal lcd_1(12, 11, 5, 4, 3, 2);

void setup() {
  lcd_1.begin(16, 2);

  lcd_1.setCursor(0, 0);
  lcd_1.print("Amulya");

  lcd_1.setCursor(0, 1);
  lcd_1.print("Roll No: 76");
}

void loop() {
}
```

### 📊 Output
The LCD displays the student name on the first row and roll number on the second row.

---

## 🌡️ 7. TMP36 - Temperature Analog Read

> **🎯 Objective:** Measure ambient temperature using a TMP36 analog temperature sensor and turn ON an LED when temperature exceeds `25°C`.

### 🔌 Circuit Connections

| Component Pin | Arduino Pin |
| :--- | :--- |
| TMP36 Left Pin (`+Vs`) | `5V` |
| TMP36 Middle Pin (`Vout`) | Analog Pin `A0` |
| TMP36 Right Pin (`GND`) | `GND` |
| Alert LED Anode (`+`) | Digital Pin `7` through `220Ω` resistor |
| Alert LED Cathode (`-`) | `GND` |

### 💻 Code

```cpp
const int tempPin = A0;
const int ledPin = 7;

void setup() {
  Serial.begin(9600);
  pinMode(ledPin, OUTPUT);
}

void loop() {
  int reading = analogRead(tempPin);
  float voltage = reading * (5.0 / 1024.0);
  float temperatureC = (voltage - 0.5) * 100.0;

  Serial.print("Temperature: ");
  Serial.print(temperatureC);
  Serial.println(" C");

  if (temperatureC > 25.0) {
    digitalWrite(ledPin, HIGH);
  } else {
    digitalWrite(ledPin, LOW);
  }

  delay(1000);
}
```

### 📊 Output
The Serial Monitor displays the temperature in Celsius. If it rises above `25°C`, the LED on Pin `7` turns ON; otherwise, it stays OFF.

```text
Temperature: 24.41 C  --> [LED OFF]
Temperature: 27.83 C  --> [LED ON]
```

---

## 🟥 8. MAX7219 4-in-1 LED Dot Matrix

> **🎯 Objective:** Interface a 4-in-1 (8x32) LED dot matrix with Arduino using SPI and the `MD_Parola` library.

### 🔌 Circuit Connections

| MAX7219 Pin | Arduino Pin |
| :--- | :--- |
| `VCC` | `5V` |
| `GND` | `GND` |
| `DIN` (Data In) | Digital Pin `11` (MOSI) |
| `CS / LOAD` | Digital Pin `10` |
| `CLK` (Clock) | Digital Pin `13` (SCK) |

### 💻 Code

```cpp
#include <MD_Parola.h>
#include <MD_MAX72xx.h>
#include <SPI.h>

#define HARDWARE_TYPE MD_MAX72XX::FC16_HW
#define MAX_DEVICES 4
#define CS_PIN 10

MD_Parola myDisplay =
  MD_Parola(HARDWARE_TYPE, CS_PIN, MAX_DEVICES);

void setup() {
  myDisplay.begin();
  myDisplay.setIntensity(5);
  myDisplay.displayClear();
  myDisplay.displayText(
    "Hello World",
    PA_CENTER,
    75,
    0,
    PA_SCROLL_RIGHT,
    PA_SCROLL_RIGHT
  );
}

void loop() {
  if (myDisplay.displayAnimate()) {
    myDisplay.displayReset();
  }
}
```

### 📊 Output
The 8x32 LED dot matrix displays the text **Hello World** scrolling continuously.

---

## 🖥️ 9. 0.96 inch OLED Display

> **🎯 Objective:** Interface a 0.96-inch monochrome I2C OLED display (SSD1306) with Arduino UNO and display student details.

### 🔌 Circuit Connections

| OLED Pin | Arduino Pin |
| :--- | :--- |
| `VCC` | `5V` or `3.3V`, as supported by the module |
| `GND` | `GND` |
| `SCL` | Analog Pin `A5` |
| `SDA` | Analog Pin `A4` |

### 💻 Code

```cpp
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_RESET -1
#define SCREEN_ADDRESS 0x3C

Adafruit_SSD1306 display(
  SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET
);

void setup() {
  Serial.begin(9600);

  if (!display.begin(SSD1306_SWITCHCAPVCC, SCREEN_ADDRESS)) {
    Serial.println(F("SSD1306 allocation failed"));
    for (;;);
  }

  display.clearDisplay();
  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);

  display.setCursor(0, 8);
  display.println("Name: Amulya");

  display.setCursor(0, 28);
  display.println("Roll No.: 76");

  display.setCursor(0, 48);
  display.println("FY B.Tech AI");

  display.display();
}

void loop() {
}
```

### 📊 Output
The 128x64 OLED screen displays the student name, roll number, and class.

---

## 🧭 10. MPU6050 Accel-Gyro to Display X, Y, and Z

> **🎯 Objective:** Interface the MPU6050 6-axis IMU sensor with Arduino UNO over I2C and display real-time accelerometer and gyroscope values on the Serial Monitor.

### 🔌 Circuit Connections

| MPU6050 Pin | Arduino Pin |
| :--- | :--- |
| `VCC` | `5V` or `3.3V`, as supported by the module |
| `GND` | `GND` |
| `SCL` | Analog Pin `A5` |
| `SDA` | Analog Pin `A4` |

### 💻 Code

```cpp
#include <Wire.h>

constexpr uint8_t MPU_ADDR = 0x68;
constexpr float ACCEL_SCALE = 9.80665f / 16384.0f;
constexpr float GYRO_SCALE = 1.0f / 131.0f;

void writeReg(uint8_t reg, uint8_t val) {
  Wire.beginTransmission(MPU_ADDR);
  Wire.write(reg);
  Wire.write(val);
  Wire.endTransmission(true);
}

void setup() {
  Serial.begin(115200);
  Wire.begin();

  writeReg(0x6B, 0x00); // Wake up MPU6050
  writeReg(0x1C, 0x00); // Accelerometer +/-2g
  writeReg(0x1B, 0x00); // Gyroscope +/-250 deg/s
}

void loop() {
  Wire.beginTransmission(MPU_ADDR);
  Wire.write(0x3B);
  Wire.endTransmission(false);

  Wire.requestFrom(
    MPU_ADDR,
    static_cast<uint8_t>(14),
    static_cast<uint8_t>(true)
  );

  if (Wire.available() == 14) {
    int16_t ax = (Wire.read() << 8) | Wire.read();
    int16_t ay = (Wire.read() << 8) | Wire.read();
    int16_t az = (Wire.read() << 8) | Wire.read();

    Wire.read();
    Wire.read(); // Skip temperature registers

    int16_t gx = (Wire.read() << 8) | Wire.read();
    int16_t gy = (Wire.read() << 8) | Wire.read();
    int16_t gz = (Wire.read() << 8) | Wire.read();

    Serial.print(F("Acc [m/s^2]: "));
    Serial.print(ax * ACCEL_SCALE, 2);
    Serial.print(F(", "));
    Serial.print(ay * ACCEL_SCALE, 2);
    Serial.print(F(", "));
    Serial.print(az * ACCEL_SCALE, 2);

    Serial.print(F(" | Gyro [deg/s]: "));
    Serial.print(gx * GYRO_SCALE, 2);
    Serial.print(F(", "));
    Serial.print(gy * GYRO_SCALE, 2);
    Serial.println(gz * GYRO_SCALE, 2);
  }

  delay(100);
}
```

### 📊 Output
The Serial Monitor at `115200` baud displays X, Y, and Z acceleration and gyroscope readings approximately every `100 ms`.

```text
Acc [m/s^2]: 0.12, -0.05, 9.81 | Gyro [deg/s]: 0.45, -0.12, 0.03
```

---

## 📶 11. LED Blinking using ESP32

> **🎯 Objective:** Blink the onboard LED connected to `GPIO 2 (D2)` of the ESP32 at 1-second intervals.

### 🔌 Circuit Connections

| Component | ESP32 Pin | Notes |
| :--- | :--- | :--- |
| Onboard LED | `GPIO2` (`D2`) | Internally connected on many ESP32 DevKit boards |

### 💻 Code

```cpp
#define ONBOARD_LED 2

void setup() {
  pinMode(ONBOARD_LED, OUTPUT);
}

void loop() {
  digitalWrite(ONBOARD_LED, HIGH);
  delay(1000);

  digitalWrite(ONBOARD_LED, LOW);
  delay(1000);
}
```

### 📊 Output
The onboard LED on `GPIO2` blinks ON for 1 second and OFF for 1 second continuously.

---

<div align="center">

Made with ⚡ by **Amulya** (Roll No. 76)

*School of Artificial Intelligence, MIT-ADT University*

</div>

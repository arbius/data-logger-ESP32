# ESP32 Data Logger - Pin and Device Configuration Documentation

## Overview
This ESP32-based data logger project collects temperature, humidity, and time data using external sensors and an RTC module. The system uses a store-and-forward approach for robust data transmission to a Node.js server.

## Pin Assignments and Connected Devices

### Digital Pins

#### Pin 13 - DHT22 Temperature/Humidity Sensor
- **Device**: DHT22 (AM2302) Temperature and Humidity Sensor
- **File**: `dth.py`
- **Code Reference**: `dht22_sensor = dht.DHT22(Pin(13))`
- **Function**: Reads temperature (converted to Fahrenheit) and humidity percentage
- **Data Collection**: Measured every 15 minutes during wake cycles

#### Pin 25 - On-Board LED
- **Device**: Built-in LED indicator
- **File**: `blink.py`, `dth.py`
- **Code Reference**: `ON_BOARD_PIN = 25`, `led_pin = Pin(ON_BOARD_PIN, Pin.OUT)`
- **Function**: Status indication through different blink patterns
- **Blink Patterns**:
  - 2 blinks: Data transmission
  - 3 blinks: Soft reset
  - 4 blinks: Hard reset
  - 5 blinks: Deep sleep reset
  - 7 blinks: Power on reset
  - 10 blinks: Unknown reset/Hardware watchdog

### I2C Bus Pins

#### Pin 33 - I2C SCL (Clock)
- **Device**: DS3231 Real-Time Clock Module
- **Files**: `getDS3231.py`, `setDS3231.py`
- **Code Reference**: `scl_pin=Pin(33)`, `i2c = I2C(scl=scl_pin, sda=sda_pin)`
- **Function**: I2C clock line for RTC communication

#### Pin 26 - I2C SDA (Data)
- **Device**: DS3231 Real-Time Clock Module
- **Files**: `getDS3231.py`, `setDS3231.py`
- **Code Reference**: `sda_pin=Pin(26)`, `i2c = I2C(scl=scl_pin, sda=sda_pin)`
- **Function**: I2C data line for RTC communication

## Connected Devices Detail

### 1. DHT22 (AM2302) Temperature/Humidity Sensor
- **Pin**: GPIO 13
- **Protocol**: One-Wire digital communication
- **Measurements**:
  - Temperature: Celsius converted to Fahrenheit `(temperature * 9 / 5) + 32`
  - Humidity: Relative humidity percentage
- **Sampling**: Every 15 minutes during active cycles
- **Error Handling**: Returns `None, None` on read failure

### 2. DS3231 Real-Time Clock Module
- **Pins**: GPIO 33 (SCL), GPIO 26 (SDA)
- **Protocol**: I2C communication
- **I2C Address**: 0x68 (104 decimal)
- **Features**:
  - Battery-backed timekeeping
  - Temperature compensation
  - Alarm functionality
  - High precision crystal oscillator
- **Functions**:
  - Time/date retrieval: `ds.get_time()`
  - Time/date setting: `ds.set_time()`
  - Temperature reading: `ds.temperature()`
- **Data Format**: Returns tuple `(year, month, day, hour, minute, second, weekday, yearday)`

### 3. On-Board LED
- **Pin**: GPIO 25
- **Type**: Digital output
- **Purpose**: System status indication
- **Control**: Direct GPIO control via `Pin.OUT`

## Power Management

### Deep Sleep Configuration
- **Duration**: 15 minutes (900,000 milliseconds)
- **Code**: `SLEEP_DURATION = 60 * 1000 * 15`
- **Wake Sources**: Timer-based wake from deep sleep
- **Power Optimization**: WiFi disconnected before sleep, all peripherals powered down

### Reset Cause Handling
The system handles different reset causes with specific LED blink patterns:
- **Power On Reset**: 7 blinks, calls main()
- **Deep Sleep Reset**: 5 blinks, calls main()
- **Soft Reset**: 3 blinks, enters REPL
- **Hard Reset**: 4 blinks, enters REPL
- **Hardware Watchdog**: 10 blinks

## Network Configuration

### WiFi Connection
- **SSID**: "Galaxy A25 5G 6737"
- **Password**: "11111111"
- **Purpose**: Data transmission to Node.js server
- **Server URL**: "http://Insp16.local:3000/time"
- **Fallback**: Local storage in `unsent_data.json` when network unavailable

## Data Flow Summary

1. **Wake from deep sleep** (every 15 minutes)
2. **Read DS3231 RTC** via I2C (pins 33, 26) for timestamp
3. **Read DHT22 sensor** via pin 13 for temperature/humidity
4. **Indicate status** via LED on pin 25
5. **Attempt WiFi connection** and data transmission
6. **Store data locally** if network unavailable
7. **Enter deep sleep** for 15 minutes

## File Dependencies

- **boot.py**: System startup, calls shell3.py
- **shell3.py**: Intermediate shell, calls dth.py
- **dth.py**: Main data collection and transmission logic
- **getDS3231.py**: RTC reading functions
- **setDS3231.py**: RTC time setting (one-time setup)
- **blink.py**: LED status indication functions
- **connect.py**: WiFi connection utilities
- **config.py**: Network configuration
- **ds3231.py**: DS3231 RTC driver library

## Setup Requirements

### Hardware Connections

#### Current Implementation:
- **DHT22 Sensor**:
  - Data pin → GPIO 13 (Pin 15, Red wire)
  - Power + pin → 19 (Pin 19, Orange wire)
  - Power - pin → 15 (Pin 15, Brown wire)

- **DS3231 RTC Module**:
  - SCL → GPIO 33 (Pin 8, Yellow wire)
  - SDA → GPIO 26 (Pin 10, Green wire)
  - Power + → 3.3V (Pin 1, Blue wire)
  - Power - → GND (Pin 32, Purple wire)

- **LED**: Built-in → GPIO 25

#### Alternative Configuration (Not Currently Used):
- **DHT22 Sensor**:
  - Data pin → GPIO 15 (Pin 23, Red wire)
  - Power + pin → 19 (Pin 19, Orange wire)
  - Power - pin → 15 (Pin 15, Brown wire)

- **DS3231 RTC Module**:
  - SCL → GPIO 16 (Pin 27, Green wire)
  - SDA → GPIO 26 (Pin 10, Yellow wire)
  - Power + → 3.3V (Pin 1, Blue wire)
  - Power - → GND (Pin 32, Purple wire)

- **LED**: Built-in → GPIO 25

### Initial RTC Setup:
```python
import connect
connect.do_connect()
import setDS3231
```

### Power Requirements:
- Battery-powered system with DS3231 backup battery for timekeeping
- 3.3V power supply for sensors and RTC module
- Ground connections for all components

This configuration provides a robust, low-power data logging solution with reliable timekeeping and sensor data collection capabilities.

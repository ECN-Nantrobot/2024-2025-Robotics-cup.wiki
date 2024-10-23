# Repository Structure
## Individual test

Individual tests are essential for verifying the functionality of specific actuators, sensors, or other hardware components before integrating them into the main firmware. These tests help isolate issues, streamline debugging, and ensure each component operates as expected.

For individual tests (e.g., testing a stepper motor), we adopt a simple and standard Arduino project structure. This approach avoids unnecessary complexity and keeps each test focused on a single component.

```
individual test/
└── component_name/
    └── component_name.ino    
```

### Guidelines
1) Simplicity is Key : each test should focus on only one component, and test only the specific functionality we need.
2) Descriptive naming
3) Documentation and comment : it's especially important here for things like how to wire the component, is there restriction on the pins (eg. it's has to be on a pwm pin) and restriction on the function we need (eg. range for speed of a motor)

## Main firmware

## Firmware folder structure

Our firmware code follows the default PlatformIO directory structure to maintain consistency and ease of navigation. Below is an overview of the folder hierarchy:

```
firmware/
├── include/
├── lib/
├── src/
└── test/
```

- **include/**: Contains all header (```.h```) files.
- **lib/**: Houses any additional libraires or dependencies.
- **src/**: Contains the mian source (```.cpp```) files.
- **test/**: Includes test scripts and test cases.

**src/**

```
README
main.cpp
Utils.cpp
BluetoothHandler.cpp
DisplayHandler.cpp
RFIDHandler.cpp
InputHandler.cpp
```

**Include/**
```
README
BluetoothHandler.h
RFIDHandler.h
DisplayHandler.h
InputHandler.h
Utils.h
Config.h
```

*You can view the complete struture in [this example repository](https://github.com/py-Alexis/ReFillit)*

## Coding standards

#### Code Formatting

- **Indentation**: Use 4 spaces for indentation.
- **Line Length**: Keep lines under 120 characters for readability.
- **Braces Placement**: Follow the Allman style for braces.

```cpp
if (condition) 
{     
    // Code block 
} else 
{
    // Code block 
}
``` 

you can just use the automatic formating from vscode (<kbd>CTRL</kbd> + <kbd>⇧ Shift</kbd> + <kbd>P</kbd> then format document)

#### Commenting and documentation
- **Function Descriptions**: Each function should have a comment block describing its purpose, parameters, and return values.
```cpp
/**
 * Initializes the Bluetooth module.
 * 
 * @param baudRate The communication speed for Bluetooth.
 * @return bool Returns true if initialization is successful.
 */
bool initializeBluetooth(int baudRate);
```

- **Inline Comments**: Use inline comments to explain complex logic or important steps within functions.
```cpp
// Check if the RFID tag is valid
if (isValidTag(tag)) {
    processTag(tag);
}
```

## Working with multiple files

1) Create header file (```.h```)
    - Declare the functions and variables you want to use in the cpp file
    example (```BluetoothHandler.h```):
```c++
#pragma once // important to avoid header file being called twice
#include "Arduino.h"
// Function declarations
void initBluetooth(String device_name);
void sendValue(int value);
```
2) Create source file (```.cpp```)
    - Define fhe function declared in the header file
    - include the corresponding header file at the top
   example: 
```c++
// include project file
#include "BluetoothHandler.h"
#include "Config.h"

// include external library
#include "BluetoothSerial.h"

BluetoothSerial SerialBT;

// Initialize Bluetooth with the device name
void initBluetooth(String device_name) {
    SerialBT.begin(device_name);
    Serial.print(SerialFAINT);
    Serial.printf("The device with name \"%s\" is started.\nNow you can pair it with Bluetooth!\n", device_name.c_str());
    Serial.print(SerialRESET);
}

// Send a value via Bluetooth
void sendValue(int value) {
    SerialBT.print("Value: ");
    SerialBT.println(value);
}

```

3) Include header file in ```main.cpp```
```c++
#include "Config.h"
#include "BluetoothHandler.h"


// Variables
String device_name = "ESP32-BT-ReFillIt";

void setup()
{
    // Initialize Serial, Bluetooth, LED, and RFID
    Serial.begin(9600);

    initBluetooth(device_name);
}


void loop()
{
    // just boilerplate code that send the value 1 to the serialBT when we 
    // click on a button
    if(digitalRead(button)){
        sendValue(1);    
    }
}

```

4) All the variable are first define in the ```config.h``` file so that all other file can have acces to them
```c++
#pragma once
#include "Arduino.h"

// Define the pins
#define button 13
#define potentiometer 35
#define yellowLED 12
#define redLED 27
#define RgbLED 25
#define rGbLED 33
#define rgBLED 32

// RFID
#define SS_PIN 5
#define RST_PIN 16

// Color for the screen
#define TFT_BORDEAU 0xC121  

extern String device_name;
```

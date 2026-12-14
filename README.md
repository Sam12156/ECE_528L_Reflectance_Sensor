# ECE 528/L - Robotics and Embedded Systems with Lab
**CSU Northridge**

**Department of Electrical and Computer Engineering**

## Lab 2: Reflectance Sensor

This lab interfaces the TI MSP432 LaunchPad with the Pololu 8-Channel QTRX Reflectance Sensor Array on the TI-RSLK MAX chassis. The value of the sensor is printed over UART in binary, and the LaunchPad LEDs show which line-maze situation the robot is in.

The program interfaces with:

* User LEDs of the TI MSP432 LaunchPad (LED1 and the RGB LED)
* 8-Channel QTRX Sensor Array 

### Objectives

1. Interface the 8-Channel QTRX Reflectance Sensor Array
2. Use GPIO to configure the pins used by the sensor array
3. Write a basic GPIO driver for the sensor array
4. Detect line-maze situations and map each one to an RGB LED color

### Required Components

| Description                 | Quantity | Manufacturer      |
|-----------------------------|----------|-------------------|
| MSP432 LaunchPad            | 1        | Texas Instruments |
| USB-A to Micro-USB Cable    | 1        | N/A               |
| TI-RSLK MAX Chassis         | 1        | Pololu            |
| 8-Channel QTRX Sensor Array | 1        | Pololu            |

### Pinout

| QTRX Sensor Array      | MSP432 LaunchPad Pin |
|------------------------|----------------------|
| Sensor Output 0 - 7    | P7.0 - P7.7          |
| Ctrl Even              | P5.3                 |
| Ctrl Odd               | P9.2                 |
| VCC                    | 5V                   |
| GND                    | GND                  |



### How the Sensor Is Read

Each channel is an IR LED and phototransistor pair. A reading works by charging and then timing the discharge of each output:

1. Turn on the IR LEDs (P5.3 and P9.2 high)
2. Make P7.0 - P7.7 outputs and drive them high
3. Wait 10 us for the outputs to charge
4. Make P7.0 - P7.7 inputs
5. Wait a fixed time (1000 us in `main.c`), then read `P7->IN`
6. Turn off the IR LEDs

Black surfaces reflect less light, so the line discharges more slowly and still reads `1`. White reads `0`.


### Line Maze Detection

`Detect_Line_Position()` in `main.c` uses a `switch` on the sensor value to set the LEDs:

| Line Maze Situation        | Sensor Value | LED1 | RGB LED  |
|----------------------------|--------------|------|----------|
| Center                     | `0001_1000`  | Off  | Green    |
| Slightly Left from Center  | `0001_1100`  | Off  | Yellow   |
| Slightly Right from Center | `0011_1000`  | Off  | Pink     |
| Far Left from Center       | `0000_0001`  | Off  | White    |
| Far Right from Center      | `1000_0000`  | Off  | Sky Blue |
| Left Turn                  | `1111_1000`  | On   | White    |
| Right Turn                 | `0001_1111`  | On   | Sky Blue |
| T-Intersection             | `1111_1111`  | Off  | Blue     |
| Dead End                   | `0000_0000`  | Off  | Red      |
| Default (anything else)    | ---          | Off  | Off      |



### Pre-Lab

**1. What does a reflectance sensor consist of? How many are on the array, and what is its operating voltage?**

Each reflectance sensor is an IR LED (emitter) paired with a phototransistor (detector). The QTRX array has 8 of them. It runs from 2.9 V to 5.5 V; on the TI-RSLK MAX it is powered from 5V. 

**2. Which control pins enable the sensors, what is their default value, and where are they connected?**

The **CTRL EVEN** and **CTRL ODD** pins enable the even- and odd-numbered IR emitters. They are pulled high on the board for default. CTRL EVEN connects to **P5.3** and CTRL ODD connects to **P9.2**.

**3. P5_0_and_P9_7_Init**

```c
void P5_0_and_P9_7_Init(void)
{
    // P5.0 as output GPIO
    P5->SEL0 &= ~0x01;
    P5->SEL1 &= ~0x01;
    P5->DIR  |=  0x01;
    P5->OUT  &= ~0x01;

    // P9.7 as output GPIO
    P9->SEL0 &= ~0x80;
    P9->SEL1 &= ~0x80;
    P9->DIR  |=  0x80;
    P9->OUT  &= ~0x80;
}
```

**4. Print_Binary**



```c
void Print_Binary(uint8_t value_to_convert)
{
        // If the input value is 0, print all zeros and return
        if (value_to_convert == 0)
        {
                printf("Binary: 0000_0000\n");
                return;
        }

        printf("Binary: ");

       
        for (int i = 7; i >= 0; i--)
        {
                printf("%d", (value_to_convert >> i) & 1);


                if (i == 4)
                {
                        printf("_");
                }
        }

        printf("\n");
}
```



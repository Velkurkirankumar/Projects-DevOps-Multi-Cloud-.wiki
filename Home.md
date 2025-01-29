# **Auto Illumination Based on Ambient Light**

### 1. Overview

This project uses a Raspberry Pi5, Picamera2, and Infrared led PWM control to automatically adjust the brightness of an IR illuminator based on ambient light conditions.The system dynamically calculates luminance values from camera frames and adjusts the brightness to maintain optimal conditions for AI/ML inference.


## 2. Research

#### 2.1. Picamera

To make a simple system that can sense ambient light, we used the [Picamera2 library](https://github.com/raspberrypi/picamera2) to take 
  pictures and measure how bright they are, and also researched this [Manual picamera2 Doc](https://datasheets.raspberrypi.com/camera/picamera2-manual.pdf) for knowing the picam briefly.

#### 2.2. Infrared LED

Researched about this [IR LED](https://www.lcsc.com/product-detail/Infrared-LED-Emitters_OSRAM-Opto-Semicon-SFH-4715AS_C2880156.html) and went through the data sheet to know about this is present inside the link.

## 3. System Flowchart and Explanation

![IR Illuminator(als)](https://github.com/user-attachments/assets/e98a2d5a-a527-463e-98f0-0a272d690c48)

## **This flowchart shows how the system works to monitor the light levels and adjust the IR LED brightness.**

**Here’s a simple breakdown of each part:**

- **Start Camera**: The process starts by turning on the camera, which keeps taking pictures to measure how bright the surroundings are. The camera works in real-time to provide data for brightness calculations.

- **Measure Ambient Light**: After the camera starts, the system checks how bright the environment is by analyzing the image. This brightness level is compared to a set value to decide if the IR light needs to be adjusted.

- **Decision Block: LT (Less) / AT (Above)**: This step checks if the brightness is above or below the set value.
  - **LT (Less)**: The light level is below the set value, meaning it is too dark.
  - **AT (Above)**: The light level is above the set value, meaning the environment is bright enough. 
  Based on this, the system decides whether to increase or decrease the IR brightness.

- **Increase IR Brightness Gradually (Left Path)**: If the environment is too dark, the system will slowly increase the IR brightness by one level until there is enough light. Then, it measures the light again to see if more adjustments are needed.

- **Decrease IR Brightness Gradually (Right Path)**: If the environment is bright enough, the system will slowly decrease the IR brightness by one level. This helps save energy and prevents too much light in already bright places. The system then measures the light again.

- **Loop State**: This process runs continuously, always checking the light level and adjusting the IR brightness to maintain a good level of lighting.

**Summary:**
- **Low Light (below threshold)**: Increase IR brightness until there is enough light.
- **Sufficient Light (above threshold)**: Decrease IR brightness to avoid wasting energy.
- **Continuous Adjustment**: The system keeps repeating the steps to adjust IR brightness smoothly without sudden changes.


## 4. Hardware Requirements
- [Raspberry Pi5](https://www.raspberrypi.com/products/raspberry-pi-5/)
- IR illuminator and Cable [FFC] Flexible Flat Cable.
- Raspberry Pi [Camera Module 3 NoIR Wide](https://www.raspberrypi.com/products/camera-module-3/) with Camera Cable(Standard-Mini|200mm).
- Raspberry Pi [27W USB-C Power supply](https://www.raspberrypi.com/products/power-supply/)
- SD card with Raspberry Pi Bookworm OS installed.



## 5. Raspberry Pi Setup Instructions and OS Installation Guide

[**Download Raspberry Pi Imager**](https://www.raspberrypi.com/documentation/computers/getting-started.html#raspberry-pi-imager) to download the Raspberry Pi Imager from the official Raspberry Pi website and follow the procedure.




## 6. Installing

#### Step 1: Hardware Setup
- Connect the IR illuminator with flexible flat cable(FFC) to RPI hat
- Attach the Raspberry Pi 5 Camera Module securely and cross check once with the command **rpicam-hello**.
- RPI hat -2D alert version v1.3.
- PowerOn the Raspberrypi 5 with the [27W USB-C Power supply](https://www.raspberrypi.com/products/power-supply/)

![Media (1)](https://github.com/user-attachments/assets/bdc46998-9e6f-4c38-96d7-6284bd3024e7)


- Here you can see the picture "above", It represents the connections to raspberrypi5 with both InfraredLed Illuminator and camera that is connected through the cable.

#### Step 2:
- Download the [ALS Project](https://github.com/slicktronix/als/tree/feature/als) branch as .zip from the github.
```
scp -r <local_path of zip file> <username>@<hostname>.local:<remote_path>
```
If you want to connect with IP Address then use this command
```
scp -r <local_path of zip file> <username>@<ip address>:<remote_path>
```
####  ssh
- To connect to a Raspberry Pi remotely from your system, you can use the following SSH command:
```
ssh <username>@<hostname>.local
```
- Unzip the file
```
unzip <source code file.zip>
```
- Change directory to the extracted file 
```
cd <source code directory>
```

- Then follow the below instructions.


#### Step 3: Software Installation
- Update the Raspberry Pi:
```
sudo apt update && sudo apt upgrade -y
```
- Install required libraries:
```
sudo apt install python3-picamera2 libcamera-tools python3-pip
pip3 install rpi_hardware_pwm numpy
```
- If the error triggers like externally environment use this command to overcome this issue and run the above commands again
```
sudo mv /usr/lib/python3.11/EXTERNALLY-MANAGED /usr/lib/python3.11/EXTERNALLY-MANAGED.old
```

#### Step 4: Run the Code

- Run the Python script:
```
python3 auto_ir_control.py
```

## 7. Features
- Automatically turns the IR illuminator on or off based on ambient light thresholds.
- Gradually adjusts the IR brightness using PWM to avoid sudden changes.
- Smooths luminance readings using a sliding window to reduce noise.
- Logs ambient brightness and IR brightness to a file.
- Records video while controlling the IR illuminator.


## 8. Libraries:

- rpi_hardware_pwm
- numpy
- picamera2


## 9. Results
- **Automatic Brightness Control**: The system kept the LED brightness at good levels according to how bright the environment was, making dark scenes more visible.
- **Resolution**: The resolution specified in the camera configuration is:
**2304 x 1296** pixels
- **Data Logging**: The logging helped to fine-tune settings and understand how the system was performing.
- **Performance**: The system worked smoothly at 30 FPS, showing that the Picamera2 and IR illuminator can handle real-time adjustments well.


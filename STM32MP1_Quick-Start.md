# Quick Start of Security Starter Kit with STM32MP1 and OPTIGA™ TPM 2.0  

## Introduction  

This page will provide AWS IoT Greengrass Demo running on the Avenger96 using the Infineon OPTIGA™ TPM 2.0 (Infineon SLB9670 or SLM9670). This demo showcases the security features and functionality of provisioning, authentication, and secure communication between the STM32MP157 and the Cloud via WiFi with AWS IoT Greengrass.  


### Prerequisite

Below are the list of Hardware and software needed to enable demonstration of the AWS IoT Greengrass and OPTIGA™ TPM 2.0 security, 
* Security Starter Kit Setup will require following 
  * Arrow 96boards Avenger96 SBC (with the STM32MP157CAC MPU installed)
  * Arrow 96boards Tresor Mezzanine card (with the OPTIGA™ TPM 2.0 installed)
  * SD card – 16GB
  * MicroUSB debug cable
  * [MEAN WELL GST60A12-P1J](https://www.arrow.com/en/products/gst60a12-p1j/mean-well-enterprises) Power Supply
* Linux PC with Minicom OR Windows PC with Putty 
* Internet connectivity (Wi-Fi/Ethernet) of Board and Host PC should be on same Network.  

### Scope of Detailed Design

The integration of AWS IoT Greengrass with STM32MP157 & OPTIGA™ TPM 2.0 to provide a secure, hardware-based gateway/edge compute device. This integration ensures the use of private key to establish device identity, which is securely stored in tamper-proof hardware devices, which prevents the device from being compromised, impersonated and other malicious activities.  

<p align="center">
<img src="https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/STM32MP1%20-%20Hw_Config.png"  width="800">
<br>
<b>Figure: Hardware Configuration</b>
</p>  

## Installation Steps  
### Hardware setup - Security Starter Kit with STM32MP1 and OPTIGA™ TPM 2.0  

The STM32MP1 board is shipped from the factory, pre-configured with the proper S3 Dip Switch settings and SD Card pre-installed. If this is not a new board out of the box, please confirm the proper hardware setup in the [Developer_Guide_STM32MP1_SSK.docx]() Section for the Hardware Setup details.  <https://www.arrow.com/en/products/stm32mp157-ssk/arrow-development-tools>

* Connect the power supply and connect MicroUSB cable to HOST PC as shown below:  
The mezzanine will be mounted on top of the Avenger96 board as shown below. When the Avenger96 board is powered-up, the Power LED on the OPTIGA™ TPM2.0 board turns on, indicating that the board is correctly connected.  

<p align="center">
<img src="https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/STM32MP1-Hw_Setup.png">
<br>
<b>Figure: Hardware Setup</b>
</p>  

### Software setup – Security Starter Kit with STM32MP1 and OPTIGA™ TPM 2.0

#### AWS Account creation and Arrow Cloud Connect tool configuration      
The items mentioned below are specific to enabling AWS Cloud Services with the Security Starter Kit and only need to be completed once. The output from these configuration steps can be reused to connect other Security Starter Kits to AWS Cloud Services. **These steps must be completed prior to running the included demo.**

1. It is presumed that the user has an AWS Management Console account needed to complete the steps listed below. Otherwise, you will need to create an account; <https://aws.amazon.com/console/>

2. Amazon Elastic Compute Cloud (Amazon EC2) is a web service that provides secure, resizable compute capacity in the cloud. It is designed to make web-scale cloud computing easier for developers.  
<br>  The user will need to configure a unique EC2 instance, which will provide a unique URL and login credentials (tied to your AWS account for the Arrow Cloud Connect Tool.  
<br>  The EC2 configuration instructions are outlined in the **Security Starter Kit Cloud Connect Installation & Setup Guide.docx**;  <https://www.arrow.com/en/products/stm32wb55-ssk/arrow-development-tools>  

#### Software Setup on Linux Host PC (For Linux Users)

1. Install console application **Minicom** on Linux PC 
2. On Linux PC, open Minicom in the Linux PC. (For debugging purpose)  
`Linux_PC:~$ sudo  minicom -s`

3. Set baud rate and other setting as per below  
  a. Baud rate 115200  
  b. Parity none  
  c. hardware flow control/software flow control none  
  d. Serial device /dev/ttyUSB0  
  e. **save the setup as dfl**  

4. After the Avenger96 board boots up, it will display below login console on minicom terminal on Linux PC. 
5. Username for board is “root” without any password (if asked for)  
<br>  ![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/Login%20Console-Minicom-Linux.jpg)  


#### Software Setup on Windows Host PC (For Windows Users)  

1. Install console application Putty on Windows Host PC  
2. Open the Host PC Device Manager and make note of the COM Port assigned for the USB connection, as shown below  
<p align="center">
<img src="https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/COM%20Port-USB%20Connection.png">
</p>  
3. Open Putty application and set the parameters as shown below.  
<br>  <u>Note:</u> Set the COM port using the one assigned by the Device Manager in step #2.  
<br>  <p align="center">
<img src="https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/Putty%20application.png">
</p>  


#### Wi-Fi Setup Avenger96 Board

1. To connect with Wi-Fi access point, execute the below command from minicom terminal (Linux Host) or Putty (Windows Host) console application.  
  a. Once the terminal window open’s, if you don’t see a command line, then hit enter.  
  `root@stm32mp1-av96:~# ./SSK_Suit_Configuration/wifi_avg.sh`  
<br>  **Note:** Enter Wi-Fi SSID and Password in the minicom or Putty (Windows Host) console.  
<p align="center">
<img src="https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/Wi-Fi%20SSID-Minicom%20console.png">
</p>  







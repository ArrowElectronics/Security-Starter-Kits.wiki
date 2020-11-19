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

The STM32MP1 board is shipped from the factory, pre-configured with the proper S3 Dip Switch settings and SD Card pre-installed. If this is not a new board out of the box, please confirm the proper hardware setup in the [Developer_Guide_STM32MP1_SSK.docx][] Section for the Hardware Setup details.  <https://www.arrow.com/en/products/stm32mp157-ssk/arrow-development-tools>

* Connect the power supply and connect MicroUSB cable to HOST PC as shown below:  
The mezzanine will be mounted on top of the Avenger96 board as shown in below. When the Avenger96 board is powered-up, the Power LED on the OPTIGA™ TPM2.0 board turns on, indicating that the board is correctly connected.  

<p align="center">
<img src="https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/STM32MP1-Hw_Setup.png">
<br>
<b>Figure: Hardware Setup</b>
</p>



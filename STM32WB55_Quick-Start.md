# Quick Start of Security Starter Kit with STM32WB55 and OPTIGA™ Trust M  

# Introduction  

<img align="right" src="https://raw.githubusercontent.com/ArrowElectronics/Security-Starter-Kits/main/images/Part%20Number%20STM32WB55-SSK1.png" width="350">  

This page will showcase FreeRTOS and MQTT running on the STM32WB55 using the OPTIGA™ TrustM (shield2go) with secure communications to the cloud via a Mobile Application (SSK APP). This demo also covers the use of AWS Cognito for Mutual authentication & provisioning between AWS IoT Core and the STM32WB55.  

## Prerequisite  

Below are the list of Hardware and software needed to enable the demonstration of the FreeRTOS running on the STM32WB55 and OPTIGA™ Trust M secure element: 
* Security Starter Kit Setup will require following  
   * Infineon Shield2Go Cloud Security OPTIGA™ Trust M  
   * ST Micro STM32WB55 evaluation kit (P-NUCLEO-WB55)  
   * Custom cable connecting OPTIGA™ Trust M with STM32WB55 P-Nucleo kit  
   * Micro USB cable (required for power and communication with the Host PC)  
* HOST PC - Linux or Windows system  
* Android or IOS mobile phone (with internet connectivity) – Not included    

<p align="center">
<img src="https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/STM32WB55%20-%20Architecture.png"  width="800">
<br>
<b>Figure: Architecture</b>
</p>  

# Installation Steps  
## Hardware setup  

The Security Starter Kit with STM32WB55 and OPTIGA™ Trust M has been shipped pre-configured with the correct jumper settings. If this is not a new kit right out of the box, please refer to the [Developer_Guide_stm32wb55_SSK.docx[() 
Section 2.1 for the proper jumper settings.   
<https://www.arrow.com/en/products/stm32wb55-ssk/arrow-development-tools>


* Connect the power supply and MicroUSB cable to HOST PC as shown below:  

<p align="center">
<img src="https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/i.MX%208X-%20Hw%20Setup.png">
<br>
<b>Figure: Hardware Setup</b>
</p>  

## Software setup – Security Starter Kit with i.MX 8X and OPTIGA™ TPM 2.0

### AWS Account creation and Arrow Cloud Connect tool configuration      
The items mentioned below are specific to enabling AWS Cloud Services with the Security Starter Kit and only need to be completed once. The output from these configuration steps can be reused to connect other Security Starter Kits to AWS Cloud Services. **These steps must be completed prior to running the included demo.**

1. It is presumed that the user has an AWS Management Console account needed to complete the steps listed below. Otherwise, you will need to create an account; <https://aws.amazon.com/console/>

2. Amazon Elastic Compute Cloud (Amazon EC2) is a web service that provides secure, resizable compute capacity in the cloud. It is designed to make web-scale cloud computing easier for developers.  
<br>  The user will need to configure a unique EC2 instance, which will provide a unique URL and login credentials (tied to your AWS account for the Arrow Cloud Connect Tool).  
<br>  The EC2 configuration instructions are outlined in the **Security Starter Kit Cloud Connect Installation & Setup Guide.docx**;  <https://www.arrow.com/en/products/imx-8x-ssk/arrow-development-tools>  

### Software Setup on Linux Host PC (For Linux Users)

1. Install console application **Minicom** on Linux PC 
2. On Linux PC, open Minicom in the Linux PC. (For debugging purpose)  
    <code><b>Linux_PC:~$</b> sudo  minicom -s</code>

3. Set baud rate and other setting as per below  
  a. Baud rate 115200  
  b. Parity none  
  c. Hardware flow control/software flow control none  
  d. Serial device /dev/ttyUSB0  
  e. **save the setup as dfl**  

4. After the AI_ML board boots up, it will display below login console on minicom terminal on Linux PC. 
5. Username for board is “root” without any password (if asked for)  
<br>  ![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/i.MX%208X-Login%20Console-Minicom-Linux.png)  


### Software Setup on Windows Host PC (For Windows Users)  

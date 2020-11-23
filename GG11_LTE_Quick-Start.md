# Quick Start of Security Starter Kit with Giant Gecko 11, Xbee3 and OPTIGA™ Trust M  

# Introduction  

<img align="right" src="https://raw.githubusercontent.com/ArrowElectronics/Security-Starter-Kits/main/images/Part%20Number%20GG11-LTE-M-SSK1.png" width="350">  

This page will showcase  FreeRTOS & MQTT demo running on the Silicon Labs Giant Gecko Starter Kit, LTE-M Expansion Kit and the Infineon OPTIGA™ Trust M (shield2go) for secure communication between the End Node and Cloud. This demo also shows the integration of AWS IoT Core for provisioning, authentication, and secure communication over LTE-M connectivity.  

## Prerequisite  

Below are the list of Hardware to enable the demonstration of the FreeRTOS running on the Giant Gecko 11 Starter Kit, LTE-M Expansion Kit and OPTIGA™ Trust M security: 
* Security Starter Kit Setup will require following  
   * Silicon Labs Giant Gecko 11 Starter Kit (SLEXP8021A)  
   * Silicon Labs LTE-M Expansion Kit (SLSTK3701A)  
   * Cellular SIM card (Hologram SIM – not shown)  
   * LTE Antenna (not shown)  
   * Infineon Shield2Go Cloud Security OPTIGA™ Trust M  
   * Custom cable to connect OPTIGA™ Trust M board with the Giant Gecko 11 Starter Kit  
   * Micro USB cable (required for power and communication with the Host PC   
* HOST PC - Linux or Windows system  
  

<p align="center">
<img src="https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/GG11-LTE_Hw_Architecture.png"  width="800">
<br>
<b>Figure: Hardware Architecture</b>
</p>  

# Installation Steps  
## Hardware setup  

The Security Starter Kit with GG11, XBee3 and OPTIGA™ Trust M has been shipped pre-configured and assembled for proper operation. If this is not a new kit right out of the box, please refer to the [Developer_Guide_GG11-LTE-M-SSK.docx]() Section 2 for the proper hardware, software and SIM card configuration.   
<https://www.arrow.com/en/products/gg11-lte-m-ssk/arrow-development-tools>


Connect the Mini USB (Power Cable) cable from the Giant Gecko 11 Starter Kit to PC as shown for power & the Micro USB cable (Debug Cable) for serial console as shown below:  

<p align="center">
<img src="https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/GG11-LTE_Hw_Setup.png.jpg">
<br>
<b>Figure: Hardware Setup</b>
</p>   


## Software Setup  

### Setup Serial console on your PC  

**For Linux:**  

1. Ensure **Minicom** is installed in Linux PC.  
2. Use Minicom for the Linux PC.    
3. Open minicom serial setup window using below command.  
    <code><b>Linux_PC:~$</b> sudo  minicom -s</code>

3. Set baud rate and other setting as per below.  
  a. Baud rate = 115200  
  b. Data = 8 bits  
  c. Parity = none  
  d. Stop = 1 bit  
  e. Flow control = none  
  f. Serial device **/dev/ttyACM0**  
  g. **save the setup as dfl**  

**For Windows:**

1. **Use Putty for the windows PC.**  
 
2. Open the Host PC Device Manager and make note of the COM port assigned to the USB connection as shown below.  
<br>  ![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/STM32WB55-COM%20Port.png)    

3. Launch Putty application, select the connection type: **Serial**, set the COM Port: **COM13** (or PC assigned COM port) and Speed: **115200** as shown below and click on “**Open**” button.  
  <br>  ![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/STM32WB55-Putty%20application.png)  

### Power ON the STM32WB55 Board  
  
Assuming that the Hardware is setup correctly and the SIM card is inserted in the slot, Power ON the board. The serial console will start showing logs as seen below.  

![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/STM32WB55-SBOOT%20logs.png)  

**Important:**  Please make note of the UID highlighted in red above. This will be required when configuring the Security Starter Kit Cloud Connect Tool outlined in section [AWS Account creation and Arrow Cloud Connect tool configuration](#AWS-Account-creation-and-Arrow-Cloud-Connect-tool-configuration).   

### Activate the included SIM card  

The included Hologram SIM card must be activated before it can be used with the DIGI® XBee3® LTE-M cellular module. This can be done by following these instructions:  

1. In the browser, navigate to <https://hologram.io/> and create a new account.  

2. Once the account has been activated, navigate to <https://dashboard.hologram.io/activate> and follow the instructions to complete the activation of your SIM card.  

    ![]()  

3. After activation, the SIM card shows in list as shown below.  

    ![]()  

[**Note:** The activation process will ask you to configure the SIM's APN to "hologram" with username and password empty. This will be done automatically through the demo on the EFM32GG11 STK.]  


### AWS Account creation and Arrow Cloud Connect tool configuration      
The items mentioned below are specific to enabling AWS Cloud Services with the Security Starter Kit and only need to be completed once. The output from these configuration steps can be reused to connect other Security Starter Kits to AWS Cloud Services. **These steps must be completed prior to running the included demo**.

1. It is presumed that the user has an AWS Management Console account needed to complete the steps listed below. Otherwise, you will need to create an account; <https://aws.amazon.com/console/>

2. Amazon Elastic Compute Cloud (Amazon EC2) is a web service that provides secure, resizable compute capacity in the cloud. It is designed to make web-scale cloud computing easier for developers.  
<br>  The user will need to configure a unique EC2 instance, which will provide a unique URL and login credentials (tied to your AWS account for the Arrow Cloud Connect Tool).  
<br>  The EC2 configuration instructions are outlined in the **Security Starter Kit Cloud Connect Installation & Setup Guide.docx**;  <https://www.arrow.com/en/products/gg11-lte-m-ssk/arrow-development-tools>  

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
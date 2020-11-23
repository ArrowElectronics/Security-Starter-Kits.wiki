# Quick Start of Security Starter Kit with i.MX 8X and OPTIGA™ TPM 2.0  

# Introduction  

<img align="right" src="https://raw.githubusercontent.com/ArrowElectronics/Security-Starter-Kits/main/images/AI_ML_Frontview.png" width="350">  

This page will provide an example and showcase the functionality of AWS IoT Greengrass on the Arrow 96boards I.IMX8X_AI_ML Board using OPTIGA™ TPM 2.0 (Infineon SLB9670 or SLM9670). This demo also exhibits provisioning, authentication and secure communication features between the gateway/edge compute solution and the Cloud.  

## Prerequisite  

Below are the list of Hardware and software needed to enable the demonstration of the AWS IoT Greengrass and OPTIGA™ TPM 2.0 security, 
* Security Starter Kit Setup will require following  
   * Arrow 96boards I.IMX8X_AI_ML  SBC  
   * Arrow 96boards Tresor Mezzanine card (with the OPTIGA™ TPM 2.0 installed)  
   * SDcard – 16GB  
   * MicroUSB debug cable  
   * Power Supply;  
       * [MEANWELL GST60A12-P1J](https://www.arrow.com/en/products/gst60a12-p1j/mean-well-enterprises)  
       * [5.5/2.1mm to 4.75/1.7mm cable DC plug converter](https://www.96boards.org/product/power/)    
* Linux PC  with Minicom OR Windows PC with Putty and winscp  
* Internet connectivity (Wi-Fi/Ethernet) of Board and Host PC should be on same Network.  


## Scope of Detailed Design  

Integration of AWS IoT Greengrass with OPTIGA™ TPM 2.0 to provide hardware-based endpoint device security. This integration ensures the use of private key to establish device identity, which is securely stored in tamper-proof hardware devices, which prevents the device from being compromised, impersonated and other malicious activities.  

<p align="center">
<img src="https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/i.MX%208X-setup%20schematic.png"  width="800">
<br>
<b>Figure: Setup Schematic</b>
</p>  

# Installation Steps  
## Hardware setup - Security Starter Kit with i.MX 8X and OPTIGA™ TPM 2.0  

The i.MX 8X-SSK is shipped from the factory, pre-configured with the SD Card installed. If this is not a new board out of the box, please confirm the proper hardware setup in the [Developer_Guide_IMX 8X SSK.docx]() Section 3.1 for the Hardware Setup details.   
<https://www.arrow.com/en/products/imx-8x-ssk/arrow-development-tools>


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

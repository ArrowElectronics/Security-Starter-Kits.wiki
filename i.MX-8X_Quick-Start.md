# Quick Start of Security Starter Kit with i.MX 8X and OPTIGA™ TPM 2.0  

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

1. Install console application Putty on Windows Host PC  
 
2. Open the Host PC Device Manager and make note of the COM Port assigned for the USB connection, as shown below  
<br>  ![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/i.MX%208X-COM%20Port-USB%20Connection.png)    

3. Open Putty application and set the parameters as shown below.  
  **Note:** Set the COM port using the one assigned by the Device Manager in step #2.  
<br>  ![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/i.MX%208X-Putty%20application.png)  


### Wi-Fi Setup on the AI_ML Board  

1. To connect with Wi-Fi access point, execute the below command from minicom terminal (Linux Host) or Putty (Windows Host) console application.  
    1. Once the terminal window open’s, if you don’t see a command line, then hit enter.  
        <code><b>root@imx8qxpaiml:~#</b>./SSK_Suit_Configuration/wifi_aiml.sh</code>  

    **Note:** Enter Wi-Fi SSID and Password in the minicom or Putty (Windows Host) console.  

    <img src="https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/i.MX%208X-Wi-Fi%20SSID-Minicom%20console.png" width="600">  


2. Verify the IP address using below command to ensure that the Linux PC and AI_ML  board are in the same network. This is needed in next steps for copying the data.  
    <code><b>root@imx8qxpaiml:~#</b> ifconfig wlan0</code>  

    <img src="https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/i.MX%208X-IP%20Address-Minicom%20console.png">


### File Sharing Setup between Host PC and AI_ML Board  
1. **For Linux Host PC**  
    1. File sharing between Linux Host PC and AI_ML board can be performed using Secure Shell Transfer Protocol i.e SCP shown in below example.  
        <code><b>Linux_PC:~$</b> scp  root@<AI_ML_IPAddr>:</code>  

    `**Doubt:** -- **Note:** The <Avg96_IPAddr> required in the command line, is as shown next to “inet addr” in the screen above. Please note Username (root) Password (root) and IP --`    

2. **For Windows Host PC**  
    1. File sharing between Windows Host PC and AI_ML board can be performed using **Winscp** tool.  
        **Note:** The Winscp tool can be downloaded from the link: <https://winscp.net/eng/download.php>  
    2. Double-click on Winscp icon to start the application.  
    3. Please enter board’s IP address (“inet addr” notated in yellow above), Username (root) and Password (root-optional) and press “Login” to connect with the AI_ML Board.  

        ![]https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/i.MX%208X-Login-Winscp.png)  
    4. Once user is connected to board, the files can be transferred using drag-and-drop feature from left to right pane. The left pane should point to the right location where the files are stored.  

        ![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/i.MX%208X-File%20transfer%20panes-Winscp.png)  

## CA Registration on SSK Cloud Connect  

Open the SSK Cloud connect tool using the newly created URL and login credentials for the SSK Cloud Connect EC2 instance, as outlined in section [AWS Account creation and Arrow Cloud Connect tool configuration](#AWS-Account-creation-and-Arrow-Cloud-Connect-tool-configuration);  

1. Login to the SSK Cloud Connect.  

    ![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/Login-SSK%20Cloud.png)  

2. Register Intermediate ROOTCA with AWS Account  
    1. User will need AWS Account registration code. To do so, collect from the SSK Cloud Connect >> Option >> Settings >> Registration code.  

        <img src="https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/AWS%20Account-registration%20code.png" width="600">  

    2. Run the Generate_Verification_Cert.sh script.  
        <code><b>root@imx8qxpaiml:~#</b> ./SSK_AWS_Demo/Generate_Verification_Cert.sh</code>  

    3. Script will ask for registration code, please copy the registration code from SSK cloud connect and paste, as shown below:  

        ![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/i.MX%208X-Generate_verification-script.png)  

    4. Copy “/IoT Greengrass/certs/rootCA.pem” and “/greengrass/certs/verificationCert.crt” from AI_ML board to Linux PC or use winscp for Windows Host mentioned in section [Wi-Fi Setup on the AI_ML Board](#Wi-Fi-Setup-on-the-AI_ML Board)  

        **Linux :**  
        <code><b>root@stm32mp1-av96:~#</b> scp /IoT Greengrass/certs/rootCA.pem  <Linux_PC_usename>@<Linux_PC_IP_Addr>:/PATH</code>  
        <code><b>root@stm32mp1-av96:~#</b> scp /IoT Greengrass/certs/verificationCert.crt  <Linux_PC_usename>@<Linux_PC_IP_Addr>:/PATH</code>  

        **Windows:**   
        Use the “WINSCP” tool to copy the files from Avenger96 boards to Windows host PC.  

    5. Upload the CA certificate (rootCA.pem) and verification certificate (verificationCert.crt), SSK  cloud connect >> Certificate >> Register CA on SSK Cloud Connect. This will get the notification “CA Certificate registered successfully”.  

        **Note:** This step may produce an “error” but will continue to function properly, if the board CA certificate was previously uploaded and registered.  

        <img src="https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/Certificates-register-SSK%20cloud.png" width="624">  
     
        ![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/CA%20Certificate-registered-SSK%20cloud.png)  
  

    > **Note:** Please save CA Certificate Number in the Notepad, this will be needed for the next steps  

3. Add OPTIGA™ TPM 2.0 Generated Device Certificate to Registered CA  
    1. Copy the content of Gateway device certificate using below command  

        <code><b>root@stm32mp1-av96:~#</b> cat /IoT Greengrass/certs/aws_device_cert.pem</code>   
           &emsp;   &emsp;&emsp;   &emsp;&emsp;  &emsp;&emsp;   &emsp;&emsp;   &emsp;&emsp;      <code>* "-----BEGIN CERTIFICATE-----\n"&bsol;</code>  
           &emsp;   &emsp;&emsp;   &emsp;&emsp;  &emsp;&emsp;   &emsp;&emsp;   &emsp;&emsp;      <code>* "...base64 data...\n"&#92;</code>  
           &emsp;   &emsp;&emsp;   &emsp;&emsp;  &emsp;&emsp;   &emsp;&emsp;   &emsp;&emsp;      <code>"-----END CERTIFICATE-----\n"</code>    

        And upload this certificate on SSK Cloud Connect >> Certificate >> Add Certificate >> Select CA certificate (Saved CA number) >> “paste certificate here” >> press, “Register”  

        <img src="https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/Device%20Certificate-SSK%20cloud.png" width="624">  

        ![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/Device%20Certificate-registered-SSK%20cloud.png)  

    > **Note:** Please save (newly generated see the Creation date) Device Certificate Number in the Notepad. This will be needed to attach the certificate to group  


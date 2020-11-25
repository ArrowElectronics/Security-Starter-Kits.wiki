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

The Security Starter Kit with STM32WB55 and OPTIGA™ Trust M has been shipped pre-configured with the correct jumper settings. If this is not a new kit right out of the box, please refer to the [Developer_Guide_stm32wb55_SSK.docx]() 
Section 2.1 for the proper jumper settings.   
<https://www.arrow.com/en/products/stm32wb55-ssk/arrow-development-tools>


Connect the Micro USB cable to the PC & the STM32WB55 board USB connector (shown below) to supply power and serial console connectivity:  

<p align="center">
<img src="https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/STM32WB55%20-Hw%20Setup.png">
<br>
<b>Figure: Hardware Setup</b>
</p>   

**Connection between OPTIGA™ Trust M with STM32WB55 board with the cable as per below table.**

| Connections No | OPTIGA™ TrustM | STM32WB55 |
| -------------- | -------------- | --------- |
| 1(Red) | VCC | CN6.4 (+3v3) |
| 2(Black) | GND | CN6.6 (GND) |
| 3(Green) | RST | CN6.3 (NRST) |
| 4(White) | SCL | CN5.10(D15) |
| 5(Orange) | SDA | CN5.9(D14) |  


## Software Setup  

### Setup Serial console on your PC  

**For Linux:**  

1. Ensure minicom is installed in Linux PC.  
2. Use Minicom for the Linux PC.    
3. Open minicom serial setup window using below command.  
    <code><b>einfochips@dell:~$</b> sudo  minicom -s</code>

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
 
2. Open Device Manager and check your COM Port as shown below.  
<br>  ![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/STM32WB55-COM%20Port.png)    

3. Launch Putty application, select the connection type: **Serial**, set the COM Port: **COM13** (or PC assigned COM port) and Speed: **115200** as shown below and click on “**Open**” button.  
  <br>  ![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/STM32WB55-Putty%20application.png)  

### Power ON the STM32WB55 Board  
  
Power ON the board. The serial console will start showing logs as seen below. Initial SBOOT logs indicate the Secure Bootloader and then the Application.  

![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/STM32WB55-SBOOT%20logs.png)  

**NOTE:** If this is not a new kit right out of the box and the user does not see the SBOOT logs as shown above, please refer to [Developer_Guide_stm32wb55_SSK.docx]() section 2.2 Software Setup for further instructions.   


### AWS Account creation and Arrow Cloud Connect tool configuration      
The items mentioned below are specific to enabling AWS Cloud Services with the Security Starter Kit and only need to be completed once. The output from these configuration steps can be reused to connect other Security Starter Kits to AWS Cloud Services. **These steps must be completed prior to running the included demo**.

1. It is presumed that the user has an AWS Management Console account needed to complete the steps listed below. Otherwise, you will need to create an account; <https://aws.amazon.com/console/>

2. Amazon Elastic Compute Cloud (Amazon EC2) is a web service that provides secure, resizable compute capacity in the cloud. It is designed to make web-scale cloud computing easier for developers.  
<br>  The user will need to configure a unique EC2 instance, which will provide a unique URL and login credentials (tied to your AWS account for the Arrow Cloud Connect Tool).  
<br>  The EC2 configuration instructions are outlined in the **Security Starter Kit Cloud Connect Installation & Setup Guide.docx**;  <https://www.arrow.com/en/products/stm32wb55-ssk/arrow-development-tools>  

### Setup for Mobile APP  

**Mobile App contains following feature:**  

* Scan and connect to nearby BLE devices running FreeRTOS  
* Act as a proxy to transmit MQTT messages between STM32WB55 and the AWS IoT cloud  
* Mutual Authentication between STM32WB55 and Mobile App  

**Prerequisite:**  

* Amazon Cognito lets you add user sign-up, sign-in, and access control to your web and mobile apps quickly and easily. Amazon Cognito scales to millions of users and supports sign-in with social identity providers.  

Please follow below steps to create AWS Cognito user. This is needed to login into the Mobile APP. 

1. If you have created the Amazon Cognito user pool in AWS console then jump to step 5, otherwise continue to step 2.  
2. To create an Amazon Cognito user pool in AWS Console.  
    * In AWS console, Open the Amazon Cognito console (Service), and choose **Manage User Pools**.   
    * Choose **Create a user pool**.  
    * Give the user pool a name, and then choose **Review defaults**.  
    * From the navigation pane, choose **App clients**, and then choose **Add an app client**.  
    * Enter a name for the app client, and then choose **Create app client**.  
    * From the navigation pane, choose **Review**, and then choose **Create pool**.   
    * Make a note of the pool ID that appears on the **General Settings** page of your user pool.   
    * From the navigation pane, choose **App clients**, and then choose **Show details**.   
    * Make a note of the app client ID and app client secret.  

3. To create an Amazon Cognito identity pool in AWS Console.  
    * In AWS Console, Open the Amazon Cognito console (Service), and choose **Manage Identity Pools**.   
    * Choose **Create new identity pool**.  
    * Enter a name for your identity pool.  
    * Expand **Authentication providers**, choose the **Cognito** tab, and then enter your user pool ID and app client ID.  
    * Choose **Create Pool**.  
    * Expand **View Details**, and make a note of the two IAM role names. Choose **Allow** to create the IAM roles for authenticated and unauthenticated identities to access Amazon Cognito.  
    * Choose **Edit identity pool**. Make a note of the identity pool ID. It should be of the form; us-west-2:12345678-1234-1234-1234-123456789012.  
  
4. To create and attach an IAM policy to the authenticated identity.  
    * In AWS console, Open the IAM console, and from the navigation pane, choose **Roles**.  
    * Find and choose your authenticated identity's role, choose **Attach policies**, and then choose **Add inline policy**.  
    * Choose the **JSON** tab and paste the following:  

        <pre>
        {"Version":"2012-10-17",
        "Statement":[
            {
             "Effect":"Allow",
             "Action":[
                "iot:AttachPolicy",
                "iot:AttachPrincipalPolicy",
                "iot:Connect",
                "iot:Publish",
                "iot:Subscribe",
                "iot:Receive",
                "iot:GetThingShadow",
                "iot:UpdateThingShadow",
                "iot:DeleteThingShadow"
             ], 
             "Resource":[
                "*"
             ]
           }
        ]
       }</pre>  

    * Choose **Review policy**, enter a name for the policy, and then choose **Create policy**.  

5. Create New User in Cognito User pool.  

    This can be done either from the Android application (login screen) or from the AWS console. In case, if a confirmation is needed this can be done from the AWS Cognito console (in Users and groups).  
    * Login AWS console - <https://aws.amazon.com/console/>    
    * AWS Console >> Cognito Service >> Manage User pool >>   
        1.	Select your newly created user pool from step #3  
    * General Settings >> Users and groups >> **Create user**  

        ![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/Create%20user-AWS%20console.png)    

    * Make a note of Username and Password, which is used for login into the Mobile APP.   

6. Create a new txt file with the following name AWS_Config.txt and enter the above noted parameters in the file i.e.  
    <pre>
    <b>AWS_REGION</b>#&lt;Enter-Region&gt;     
    <b>AWS_IOT_POLICY</b>#STM32WB55-policy  
    <b>AWS_COGNITO_IDENTITY_POOLID</b>#&lt;Enter-Identity-Pool-ID&gt;  
    <b>AWS_COGNITO_USER_POOLID</b>#&lt;Enter-User-Pool-ID&gt;  
    <b>AWS_COGNITO_USER_APPCLIENTID</b>#&lt;Enter-User-App-ID&gt;  
    <b>AWS_COGNITO_USER_APPCLIENTSECRET</b>#&lt;Enter-User-App-SECRET&gt;</pre>    

7. Install Mobile APK and run. Can be found on the link listed below;   
    <https://www.arrow.com/en/products/stm32wb55-ssk/arrow-development-tools>  

8. **Follow for FIRST TIME SETUP ONLY**,  (otherwise press “SKIP”)  
    Click on “Browse for the Cognito details” and upload the **AWS_Config.txt** file created in step#6, verify the configurations, and then Press “**Save**” button on screen as shown - **First Time configuration screen**  

    **Note:** If the Mobile App crashes after clicking “save”, please ensure the information in the AWS_Config.txt file was entered exactly as shown  

    ![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/SSK%20App-Configuration.png)  


## DEMO SETUP  

### FreeRTOS MQTT Demo configuration  

[**Note:** It is presumed that user has successfully created their own AWS account and completed the creation of an AWS EC2 instance for the Cloud Connect Tool, as outlined in Section [AWS Account creation and Arrow Cloud Connect tool configuration](#AWS-Account-creation-and-Arrow-Cloud-Connect-tool-configuration).  

* Enter the URL that was provided during the configuration of the AWS EC2 instance and outlined in the Security Starter Kit Cloud Connect Installation Guide.  
* Login to the SSK Cloud Connect tool with your AWS Active Credentials, which were created when configuring your AWS EC2 instance.  

![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/Login-SSK%20Cloud.png)  

1. **STM32WB55 Quick Demo Setup**

    1. Collect STM32WB55 **MAC Address** from serial console by pressing the reset button of the board.  

        ![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/STM32WB55-MAC%20Address.png)  

    2. Open the STM32WB55 demo page. Go to SSK Cloud Connect >> Demo >> STM32WB55-SSK.  

        ![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/SSK%20Demo-STM32WB55.png)  

    3. Click on “Setup” button.  
    4. Enter MAC address and click on “setup” button.  

        **Note:** If “Setup Failed” error is seen, press Reset button and follow steps 3 & 4 again.  

        ![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/Setup-STM32WB55-SSK.png)  
        ![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/Setup-STM32WB55-success.png)  

2. Sign into the App using the Cognito user credentials as mentioned above section [Setup for Mobile App](#Setup-for-Mobile-App) step #5.  

    ![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/Signin-App.png)  

3. Configure Endpoint URL into the device  

    * Copy Endpoint URL from SSK Cloud Connect >> settings  

        ![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/Copy_Endpoint_URL.png)  

    * Press the SW2 button and Reset the board (By Pressing “Reset” button as shown in figure "Hardware Setup"). It will ask to enter endpoint URL on Serial console screen as below.  

        ![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/Enter-Endpoint-URL_Serial%20console.png)  

    * Paste the Endpoint URL here and press the “Enter” key on keyboard. (Note: Default Echo is OFF, so cannot see your Endpoint URL value.)  

    * So, to verify that the correct endpoint URL was entered, on the serial console it will display the URL as shown above (with yellow marked).   

4. **Scan and Pairing the STM32WB55 with Mobile**.    

    1. Click on the SCAN FOR BLE DEVICES button. Connect and Pair with STM32WB55 device. On the serial console to Press “Y” if passkey is match with mobile pair key.  

        ![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/Scan_and_Pairing-STM32WB55.png)  

This Demo shows how FreeRTOS based BLE device can securely communicate with AWS IoT Core Services via Mobile APP as a proxy. Only Authenticated devices can communicate with the Mobile app and the AWS cloud, which is achieved by implementing the **mutual authentication service** with help of OPTIGA™ Trust M Chip.

* On SSK Cloud Connect, one can check the demo   
    **SSK Cloud Connect >> Demo >> STM32WB55-SSK**  

    ![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/Check-STM32WB55-SSK-demo.png)  

    * **MQTT Message will display on the screen i.e. BLE MQTT Message Count 2!**  

        ![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/STM32WB55-MQTT-message.png)  

    * On SSK Cloud Connect dashboard, MQTT Messages are received to AWS Cloud securely using hardware security chip - OPTIGA™ Trust M.  
    * Background Logs – Displays the Secure bootloader, BLE Application and OPTIGA™ Trust M message on dashboard as continuous scroller.   

* If a user wants to reset the Setup   
    * Please follow **SSK Cloud Connect** >> **Demo** >> **STM32WB55-SSK** >> **Press “Reset” button**   
    * **Reboot the STM32WB55 board by pressing the “Reset” Button**.  

    ![](https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/Demo-STM32WB55-SSK_reset.png)  


## Demo Inference  

The Security Stater kit with STM32WB55 and OPTIGA™ Trust M Demo provides examples of the below listed functionalities:   
1. **AWS Cognito** – It provides simple user identity and data synchronization service that helps securely manage and synchronize App data for your users across their mobile devices.  
2. **Mutual Authentication** – the STM32WB55 device performs mutual authentication with the Mobile APP using OPTIGA™ Trust M before starting any communication. So only, an authenticated device can communicate with the AWS IoT Core Services via Mobile APP.  
3. **Secure Communication** – secure communications between AWS IoT Core Services and the STM32WB55 are ensured by storing the session credentials in the OPTIGA™ Trust M.  
4. **FreeRTOS** – Used open-sourced FreeRTOS for the driver and Application development, includes securely connecting your small, low-power devices to AWS cloud services like [AWS IoT Core](https://aws.amazon.com/iot-core/).   
5. **Secure Boot** – Enabled secure bootloader features on STM32WB55 Board.  

**Note:** For more details about all above functionalities, please refer the following documents, located here; <https://www.arrow.com/en/products/stm32wb55-ssk/arrow-development-tools>  

* Developer_Guide_STM32WB55_SSK.docx   
* Security Starter Kit Cloud Connect Installation & Setup Guide.docx  
* Security Starter Kit Cloud Connect Users Guide.docx  

### [Return to Top](#Introduction)  

### [Return to the Parent page](Wireless-End-Node-Kits)  

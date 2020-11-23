## Wireless End Node Security Kits with OPTIGA™ Trust M  
These boards support Bluetooth® LE and LTE-M connectivity. Trust M S2GO, which includes the OPTIGA™ Trust M, connects to the STM32WB55 EVK or the Silicon Labs Giant Gecko board. Arrow provides Android & iOS based mobile applications, which function as the BLE to WiFi conversion for AWS cloud services connectivity.  

#### Trust M S2GO Board  
<img align="right" src="https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/Trust%20M%20S2GO%20board_transparent.png" width="100">  

Shield2Go (S2GO Board) for OPTIGA™ Trust M offers a unique evaluation experience for developers building security solutions — the board has one OPTIGA™ Trust M security chip on an easy to handle PCB. It provides a root of trust in the form of a unique X.509 certificate coupled with hardware support to establish a TLS (Transport Layer Security) connection between devices and cloud, forming a robust basis for secured communication. All these features enable the rapid evaluation and development of secure IoT systems.  

**Features**    
* CC EAL6+ (high) certified high-end security controller — ECC NIST P-256/P-384, RSA® 1024/2048, SHA-256, TRNG/DRNG
* I2C interface with shielded connection  
* Hibernate mode for zero power consumption  

<br>  

<p align="center"><img src="https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/Wireless%20End%20Node%20Solutions.png"><br> <b>Figure: Wireless End Node Solutions</b></p>  

<br>  

#### [Security Starter Kit with ST Micro STM32WB55 and OPTIGA™ Trust M](STM32WB55_Quick-Start)    
This combination includes a Trust M S2GO board and the ST Micro P-Nucleo-WB55 EVK. It supports BLE and Bluetooth® 5 connectivity. iOS and Android mobile apps are provided.  

#### [Security Starter Kit with Giant Gecko 11, XBee3 Module and OPTIGA™ Trust M](GG11_LTE_Quick-Start) 
This combination includes a Trust M S2GO board, Silicon Labs Giant Gecko 11 board, and XBee3 module for LTE-M connectivity.  

<p align="center">
<img src="https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/STM32WB55.png" width="300"> &nbsp;&nbsp;   &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;
<img src="https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/Gaint%20Gecko%2011-LTE%20Security%20starter%20kit.png" width="350">
</p>  
<p align="center"><b>ST Micro STM32WB55  &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp; &nbsp;&nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;  &nbsp;&nbsp;&nbsp;  &nbsp;&nbsp;  &nbsp;&nbsp;   &nbsp;&nbsp; Giant Gecko 11 & XBee3 Module</b> &nbsp;&nbsp; </p>  

<br>  

### Security Features Incorporated in the Wireless End Node Kits  

| Security Feature | Implemented Description |
|-----------------:|:------------------------|
| Unique device identity | EUI64 is used for unique device identifier. Stored in the OPTIGA™ Trust M |
| Secure boot | Secure boot is performed in the bootloader |
| Secure OTA updates | Verified the signed firmware using OPTIGA™ Trust M feature |
| Secure data (encryption) | Data encrypted and decrypted using the OPTIGA™ Trust M |
| Device authentication | Device authentication feature enabled in the OPTIGA™ Trust M |
| Device management (allow/deny) | Performed in AWS cloud |
| X.509 certificate support | A digital certificate to verify that a public key belongs to the hostname/domain, organization, or individual contained within the certificate. |
| Isolation of secure firmware from non-secure application | Stored in OPTIGA™ Trust M |
| Isolation of credentials (keys) in a tamper-resistant element | Stored in OPTIGA™ Trust M |
| Secure supply chain | Register RootCA in AWS and using RootCA creating the device certificate. Intermediate CA not used. Private key and device certificate are stored in the OPTIGA™ Trust M |  

### [Return to the Parent page](https://github.com/ArrowElectronics/Security-Starter-Kits/wiki)  

## Next Steps
* [Kit with STM32WB55](STM32WB55_Quick-Start)  
* [Kit with Mighty Gecko](GG11_LTE_Quick-Start) 






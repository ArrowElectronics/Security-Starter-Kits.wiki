# Introduction
The security of connected devices is a growing concern and is now a top priority at every stage of the product design. Security has many aspects and
breaches can occur along any single point of weakness. A comprehensive approach to device and system security is paramount and requires a thorough understanding of the relevant IoT security standards, security features required to mitigate risks, and implementation details.  
Arrow has worked closely with several technology suppliers to create a set of solutions that employ ten major security features and take the guesswork out of implementation and reduce your overall time to market. Using an open-source software framework, the Arrow Security Starter Kits integrate readily available wireless evaluation kits and Arrow’s 96Boards compliant single-board computers (SBCs) with Infineon’s OPTIGA™ TPM 2.0 & OPTIGA™ Trust M security solutions and AWS cloud services. Using these kits, device makers can easily add security to their end products while adhering to the latest security standards, including ETSI TS 103 645, NISTIR 8259A, and ISO 27001.

**Arrow Security Starter Kit Platforms Include Four Kits:**  

Two gateway/edge compute kits with the Infineon OPTIGA™ TPM 2.0 and  
* Arrow 96Boards SBC with the STM32MP157 MPU  
* Arrow 96Boards SBC with the i.MX 8X application processor  

Two wireless end node kits with the Infineon OPTIGA™ Trust M and  
* Silicon Labs Giant Gecko 11 and XBee3 module for LTE-M solution  
* ST Micro STM32WB55 for BLE and Bluetooth® 5 solutions  

## Gateways/Edge Compute Solution with Infineon OPTIGA™ Trusted Platform Module (TPM) 2.0  
These kits use OPTIGA™ TPM 2.0 with AWS services to develop a gateway or edge compute solution enabled with a hardware layer security. They include a Tresor Mezzanine board with the OPTIGA™ TPM 2.0 and the Arrow 96Boards SBCs based on ST Micro STM32MP1 or NXP i.MX 8X processors.  

#### Tresor Mezzanine OPTIGA™ TPM 2.0  
The Tresor Mezzanine Board adds advanced security features to the 96Boards SBCs. It includes the OPTIGA™ SLB9670x TPM 2.0 that supports the following features:  
<img align="right" src="https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/tresor%20mezzanine%20optiga%20tpm.png" width="220">  

* Compliant to TPM Main Specification, Family "2.0"
* Hardware and firmware are validated according to FIPS 140-2 Level 2
* Random Number Generator (RNG) according to NIST SP800-90A
* Full personalization with Endorsement Key (EK) and EK certificate
* 24 PCRs (SHA-1 or SHA-256)
* SPI interface  

#### Security Starter Kit with ST Micro STM32MP1 and Infineon OPTIGA™ TPM 2.0
STM32MP1 microprocessor includes dual Arm® Cortex® A7 and Cortex® M4 cores and supports the Arm TrustZone® peripherals and active tamper security features.  
  

#### Security Starter Kit with NXP i.MX 8X and Infineon OPTIGA™ TPM 2.0 
The NXP i.MX 8X processor has a quad-core 64-bit Arm® Cortex® A35, dedicated GPU, and VPU. Advanced security features supported by the application processor include AHAB secure and encrypted boot, random number generator, and RSA up to 4096.  

<p align="center">
<img src="https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/Avenger96.png" width="200"> &nbsp;&nbsp;   &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;
<img src="https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/ai_ml.png" width="280">
</p>  
<p align="center"><b>ST Micro STM32MP1  &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp; &nbsp;&nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;  &nbsp;&nbsp;&nbsp;  &nbsp;&nbsp;  &nbsp;&nbsp;   &nbsp;&nbsp; NXP i.MX 8X</b> &nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp; </p>  

### Security Features Incorporated in the Gateway/Edge Compute Kits  

| Security Feature | Implemented Description |
|-----------------:|:------------------------|
| Unique device identity | EUI64 is used for unique device identifier. Stored in the OPTIGA™ TPM 2.0|
| Secure boot | Software based secure boot feature performed in OPTIGA™ TPM 2.0 |
| Secure OTA updates | Implemented software-based capability for OTA updates implemented in OPTIGA™ TPM 2.0 | 
| Secure data (encryption) | Data encrypted and decrypted using the OPTIGA™ TPM 2.0 | 
| Device authentication | Device authentication feature enabled in the OPTIGA™ TPM2.0 |
| Device management (allow/deny) | Performed in the AWS cloud |
| X.509 certificate support | A digital certificate to verify that a public key belongs to the hostname/domain, organization, or individual contained within the certificate. |
| Isolation of secure firmware from non-secure application | Stored in OPTIGA™ TPM 2.0 |
| Isolation of credentials (keys) in a tamper-resistant element | Stored in OPTIGA™ TPM 2.0 |
| Secure supply chain | Register RootCA in AWS and using RootCA creating the device certificate. Intermediate CA not used. Private key and device certificate are stored in the OPTIGA™ TPM 2.0 |  

## Wireless End Node Security Kits with OPTIGA™ Trust M  
These boards support Bluetooth® LE and LTE-M connectivity. Trust M S2GO, which includes the OPTIGA™ Trust M, connects to the ST STM32WB55 EVK or the Silicon Labs Giant Gecko board. Arrow provides Android & iOS based mobile applications, which function as the BLE to WiFi conversion for AWS cloud services connectivity.  

#### Trust M S2GO Board  
<img align="right" src="https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/Trust%20M%20S2GO%20board_transparent.png" width="100">  

Shield2Go (S2GO Board) for OPTIGA™ Trust M offers a unique evaluation experience for developers building security solutions — the board has one OPTIGA™ Trust M security chip on an easy to handle PCB. It provides a root of trust in the form of a unique X.509 certificate coupled with hardware support to establish a TLS (Transport Layer Security) connection between devices and cloud, forming a robust basis for secured communication. All these features enable the rapid evaluation and development of secure IoT systems.  

**Features**    
* CC EAL6+ (high) certified high-end security controller — ECC NIST P-256/P-384, RSA® 1024/2048, SHA-256, TRNG/DRNG
* I2C interface with shielded connection  
* Hibernate mode for zero power consumption  


#### Security Starter Kit with ST Micro STM32WB55 and OPTIGA™ Trust M    
This combination includes a Trust M S2GO board and the ST Micro P-Nucleo-WB55 EVK. It supports BLE and Bluetooth® 5 connectivity. iOS and Android mobile apps are provided.  

#### Security Starter Kit with Giant Gecko 11, XBee3 Module and OPTIGA™ Trust M 
This combination includes a Trust M S2GO board, Silicon Labs Giant Gecko 11 board, and XBee3 module for LTE-M connectivity.  

<p align="center">
<img src="https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/STM32WB55.png" width="300"> &nbsp;&nbsp;   &nbsp;&nbsp; &nbsp;&nbsp;&nbsp;
<img src="https://github.com/ArrowElectronics/Security-Starter-Kits/blob/main/images/Gaint%20Gecko%2011-LTE%20Security%20starter%20kit.png" width="350">
</p>  
<p align="center"><b>ST Micro STM32WB55  &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;&nbsp; &nbsp; &nbsp;&nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp;  &nbsp;&nbsp;&nbsp;  &nbsp;&nbsp;  &nbsp;&nbsp;   &nbsp;&nbsp; Giant Gecko 11 & XBee3 Module</b> &nbsp;&nbsp; </p>  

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

### Further Details
See [product brief]() for a summary of product features and benefits.

## Next Steps
Click on the link the corresponds to your product.  
* [STM32MP1]()  
* [i.MX 8X]()  
* [STM32WB55]()  
* [Mighty Gecko]()  





# Obfuscation Revealed: Leveraging Electromagnetic Signals for Obfuscated Malware Classification

This repository contains documentation of code, datasets and models for the paper Obfuscation Revealed: Leveraging Electromagnetic Signals for Obfuscated Malware Classification published in ACSAC 2021.

# Structure of the wiki
The wiki structure is as follows
1. The dataset for malware and benign executable 
2. Data acquisition code for reproducing the EM traces capture
3. Analysis Tools to reproduce the results of Machine Learning (ML) and Deep Learning (DL) models
4. Pre-trained models contains all the pre-trained models for each scenario of ML and DL algorithms.

# Malware and benign dataset

## Requirements
The dataset contains compiled ARM executables for both malware and benign dataset. Executables were compiled on Linux raspberrypi 4.19.57-v7+ ARM.

## Usage
All executables can be executed directly on target device. The dataset was categorised in 5 different families: bashlite, gonnacry, mirai, rootkit, goodware. Except rootkits which require to be installed as follow:

### Keysniffer rootkit

Rootkit installation:
```
sudo insmod kisni-4.19.57-v7+.ko
```
For rootkit uninstallation:
```
sudo rmmod kisni-4.19.57-v7+.ko
```

### MaK_It rookit
Run it only once per target device reboot:
```bash
ARG1=".maK_it"
ARG2="33"
rm -f /dev/$ARG1 #Making sure it's cleared
echo "Creating virtual device /dev/$ARG1"
mknod /dev/$ARG1 c $ARG2 0
chmod 777 /dev/$ARG1
echo "Keys will be logged to virtual device."
```
For rootkit uninstallation:
```
echo "debug" > /dev/.maK_it ; echo "modReveal" > /dev/.maK_it; #Un-hide rookit
sudo rmmod maK_it4.19.57-v7+.ko; #Uninstall rootkit
```
For rootkit installation:
```
sudo insmod maK_it4.19.57-v7+.ko
```
For details of commands to execute malware on target device, please refer to subfolder `cmdFiles`

*Note: This repository is made for research purpose. We are not liable or responsible for any damage caused by the installation of viruses or malware on your computer, software, equipment or other property due to your access to this repository or any other use of this repository.*

# Data acquisition
The current repository contains all the scripts needed to interact with data acquisition interfaces published in the paper: "Obfuscation Revealed: Electromagnetic obfuscated malware classification".

## Requirements

This repository supports PicoScope® 6000 Series oscilloscope. To install required Python packages:
```bash
pip install -r requirements.txt
```

## Data acquisition setup
[[images/hardware.jpg]]
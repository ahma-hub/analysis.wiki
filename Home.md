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

### Target device
We use Raspberry Pi (1,2,3) in our setup. It is connected to the host analysis machine over Ethernet via SSH. The SSH IP configuration can be modified in `generate_traces_pico.py `.

```python
ssh.connect('192.168.1.177', username='pi')
```

### Oscilloscope, Amplifiers and Probe
We use Langer PA-303 +30dB for amplifier, connected to a H-Field Probe (Langer RF-R 0.3-3) and  Picoscope 6407 1GHz bandwith. The probe through amplifier is connected to port A, while the trigger from target device is connected to port B of the Picoscope. 

### Wrapper configuration

To trigger the oscilloscope, we launch a [wrapper](./wrapper) program on the device. This wrapper will simply send the trigger and launch the program we want to monitor for the according time. It is automatically called by generate\_traces\_pico.py. You just need to precise its path on the monitored device. The compiled wrapper must be stored in `/home/pi/wrapper` or can be modified in `generate_traces_pico.py `.

### Command file

You now need to provide the list of commands you want to monitor in a CSV-like file cmdFile.

The file must be of this form: `pretrigger-command,command,tag`Every loop iteration will, for each line of the cmdFile, do the following:

1. Execute the `pretrigger command` on the device via SSH
2. Arm the oscilloscope
3. Trigger the oscilloscope and execute the monitored `command`
4. Record the data in a file named `tag-$randomId.dat`

Example of a command file for launching keysniffer:
```
sudo rmmod kisni,./keyemu/emu.sh A 10,keyemu
sudo insmod keysniffer/kisni-4.19.57-v7+.ko,./keyemu/emu.sh A 10,keyemu_kisni
```

### Launch process traces capture
Example of traces capture:
```bash
./generate_traces_pico.py ./cmdFiles/cmdFile_bashlite.csv -c 3000 -d ./bashlite-2.43s-2Mss/ -t B --timebase 80 -n 5000000
```

This will capture 3000 traces from the oscilloscope, execute Bashlite malware on target device with path defined in cmdFile_bashlite.csv, and output traces to folder `./bashlite-2.43s-2Mss` on host analysis machine. The oscilloscope will be executed in Block mode for oscilloscope under sampling frequency "80". For more details please refer to `data-acquisition` repository.

# Analysis Tools

# Pre-trained models


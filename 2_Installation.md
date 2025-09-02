The Creality WB-01 has limited storage space so a microSD card is used to extend the file system. Make sure it's inserted before attempting this step! You can now SSH into the device with a terminal app, to offload as much as possible from the device for the actual installation

<img width="788" height="680" alt="terminal" src="https://github.com/user-attachments/assets/6b7f6742-e6bd-4388-8749-077a3bc73599" />

## Step 1 - Format microSD card

KlipperWrt releases are tagged so the script changes for every release, it's important you stay on the tag for the release you are using when you copy the commands. At the point of writing the latest release is v4.2

<img width="474" height="665" alt="selecttag" src="https://github.com/user-attachments/assets/8d33c729-e4ec-437d-a760-44aea8c1a1dc" />

Now the instructions in the readme are in sync with the release so you can go ahead and use the first script

<img width="850" height="188" alt="Screenshot_20250820_235443" src="https://github.com/user-attachments/assets/8842f0d6-f6e7-40fd-b6d5-7e47776435e7" />

Copy and paste the commands from the correctly tagged readme automatic installation section to your SSH session and follow the instructions

<img width="906" height="758" alt="Screenshot_20250823_011733" src="https://github.com/user-attachments/assets/a960d01a-72a2-4387-8530-77b51e062994" />

Typical output for the first script. Reboot using the command ```reboot``` and wait for the device to restart

## Step 2 - Run the installation script

Log back in via SSH in a terminal and copy the commands for the install script from the readme Automatic Installation section

<img width="1041" height="181" alt="Screenshot_20250823_013033" src="https://github.com/user-attachments/assets/cf6afa3c-e50b-4ae7-bce7-3db8da97417f" />

Paste into your SSH session

<img width="978" height="641" alt="Screenshot_20250823_013144" src="https://github.com/user-attachments/assets/ceeb8c38-1a33-40b4-9c7b-0cc737783e7b" />

You will be asked to confirm the box has a stable internet connection upon which it will create a new swapfile on the /overlay and proceed to update and install dependencies for Klipper & Moonraker before installing those applications. At that point it will ask which client interface to install.

<img width="328" height="248" alt="Screenshot_20250824_023444" src="https://github.com/user-attachments/assets/60b82e7c-96b0-4d4b-b4ec-71da7ba0499b" />

Installation will proceed with the chosen client before adding zeroconf, webcam streaming and log rotation, finally the second script will ask you to reboot. Give it a few minutes and login via a browser with either http://openwrt.local or the boxes assigned IP address

<img width="912" height="439" alt="Screenshot_20250902_010433" src="https://github.com/user-attachments/assets/ee42bf05-d197-44c3-96cb-3568d3dcf6e4" />

Now you just need to copy a printer.cfg from klipper that matches your printer or download it from your printer manufacturer.

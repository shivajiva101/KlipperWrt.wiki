The Creality WB-01 has limited storage space so a microSD card is used to extend the file system. Make sure it's inserted before attempting this step! You can now SSH into the device with either the terminal app provided in the Luci admin interface or preferrably your favourite terminal, to offload from the device for the installation

<img width="788" height="680" alt="terminal" src="https://github.com/user-attachments/assets/6b7f6742-e6bd-4388-8749-077a3bc73599" />


Not recommended but successful installation is possible

<img width="961" height="616" alt="luci_ttyd" src="https://github.com/user-attachments/assets/7411ff75-8699-47ac-abd5-da595f3fe327" />

## Step 1 - Format microSD card

KlipperWrt releases are tagged so the script changes for every release, it's important you stay on the tag for the release you are using when you copy the commands. At the point of writing the latest release is v4.2

<img width="474" height="665" alt="selecttag" src="https://github.com/user-attachments/assets/8d33c729-e4ec-437d-a760-44aea8c1a1dc" />

Now the instructions in the readme are in sync with the release so you can go ahead and use the first script

<img width="850" height="188" alt="Screenshot_20250820_235443" src="https://github.com/user-attachments/assets/8842f0d6-f6e7-40fd-b6d5-7e47776435e7" />

copy and paste the commands in to your SSH session and follow the instructions

<img width="906" height="758" alt="Screenshot_20250823_011733" src="https://github.com/user-attachments/assets/a960d01a-72a2-4387-8530-77b51e062994" />

Typical output for the first script. Reboot using the command ```reboot``` and wait for the device to restart

## Step 2 - Run the installation script

Copy the commands for the install script

<img width="1041" height="181" alt="Screenshot_20250823_013033" src="https://github.com/user-attachments/assets/cf6afa3c-e50b-4ae7-bce7-3db8da97417f" />

Paste into your SSH session

<img width="978" height="641" alt="Screenshot_20250823_013144" src="https://github.com/user-attachments/assets/ceeb8c38-1a33-40b4-9c7b-0cc737783e7b" />




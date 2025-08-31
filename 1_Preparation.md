**You will need:**

* 8GB micro SD card - chipset limitation, larger memory capacity cards don't play nicely.
* 5V PSU(& USB lead) - **IMPORTANT!** should be capable of supplying at least 3.5A (17W).
* LAN Cable - used to connect to your main router once the devce has been setup via the access point.

with those requirements met, the first step is to get the klipperwrt [firmware](https://github.com/shivajiva101/KlipperWrt/releases/latest) on the device, making a note of the tag for the release.

## Step 1 - Flashing:

1. Copy `cxsw_update.tar.bz2` to the root of a FAT32 formatted microSD card.
2. Turn on the device, wait for it to start, then insert the card. The stock firmware reads the `install.sh` script file inside the archive and flashes the new OpenWrt firmware.

## Step 2 - Connecting to the Device:

The newly flashed firmware has wifi enabled by default, uses a static address and dhcp server to create a wifi access point called OpenWRT that you can use to connect to your Creality WB-01 initially, so you can modify the configuration to suit the installation requirement. First step is to connect to the wireless access point OpenWRT.

<img width="438" height="146" alt="Screenshot_20250830_001551" src="https://github.com/user-attachments/assets/9166335c-4179-4591-8831-fdb8db749230" />

Once connected, check the connections default gateway address is correctly set to `192.168.1.1`

![AP Connection](https://github.com/shivajiva101/klipperwrt/blob/main/img/ap_connection.png)

Now you can access the Luci web interface in your browser with the gateway address on port 81 ``` http://192.168.1.1:81``` Admin for the device is on http port 81 intentionally so it doesn't clash with the Klipper client. The login password isn't set so you can click the Log in button to continue, **remember it MUST be set at some point for network security!**

![Luci AP login](https://github.com/shivajiva101/klipperwrt/blob/main/img/luci_login_ap.png)

You should see the status page.

![Luci status](https://github.com/shivajiva101/klipperwrt/blob/main/img/luci_status.png)

## Step 3 - Modifying the LAN interface to DHCP client:

The installation script requires a stable connection, this is achieved by connecting the lan interface to your main router with an ethernet cable, so it can access the assets required from the internet without the overhead of a wireless connection.

Select Network->Interfaces via the menu.

![Luci network interfaces](https://github.com/shivajiva101/klipperwrt/blob/main/img/luci_lan_interfaces.png)

Edit the interface settings.

![Luci LAN edit](https://github.com/shivajiva101/klipperwrt/blob/main/img/luci_lan_edit.png)

Change the lan interface from Static address to DHCP client.

![Luci network protocol](https://github.com/shivajiva101/klipperwrt/blob/main/img/luci_lan_client.png)

Confirm by clicking the Switch Protocol button and then click the Save button.

![Switch Protocol](https://github.com/shivajiva101/klipperwrt/blob/main/img/luci_lan_switch_protocol.png)

Save the changes and then select Apply unchecked - this prevents the changes being rolled back when the interface can't connect on the same IP.

![Luci network interfaces](https://github.com/shivajiva101/klipperwrt/blob/main/img/luci_lan_apply.png)

Wait 20 seconds before disconnecting from the OpenWrt wireless AP and plugging in the LAN cable. Your main routers DHCP server will assign the Creality box an IP address, use your main routers admin interface to find that address and make a note of it. The image below shows an address assignment when the main routers default subnet is `192.168.0.x`

![Luci login](https://github.com/shivajiva101/klipperwrt/blob/main/img/luci_login_client.png)

Login using root, leave the password field blank.

## Step 4 - Configure Terminal App for DHCP client

Access Services->Terminal via the menu.

![Luci terminal select](https://github.com/shivajiva101/klipperwrt/blob/main/img/luci_terminal_select.png)

You will be met with this screen.

![Luci terminal bad](https://github.com/shivajiva101/klipperwrt/blob/main/img/luci_terminal_bad.png)

Hit the config tab and change the interface to Bridge.

![Luci terminal config](https://github.com/shivajiva101/klipperwrt/blob/main/img/luci_terminal_config.png)


Now save and apply

![Luci terminal config](https://github.com/shivajiva101/klipperwrt/blob/main/img/luci_terminal_config_apply.png)

Return to the Terminal tab and login to check functionality.

![Luci terminal login](https://github.com/shivajiva101/klipperwrt/blob/main/img/luci_terminal_login.png)

## Step 5 - Create a wireless connection to your main router

Next step is to create a connection to your main routers wireless AP, consequentially creating the `wwan` interface and `wan` firewall zone in the process. Select Network->Wireless from the menu.

![Luci wireless select](https://github.com/shivajiva101/klipperwrt/blob/main/img/luci_wireless_select.png)

Scan for your main router wireless AP.

![Luci wireless scan](https://github.com/shivajiva101/klipperwrt/blob/main/img/luci_wireless_scan.png)

Scanning takes a few moments.

![Luci wireless scanning](https://github.com/shivajiva101/klipperwrt/blob/main/img/luci_wireless_scanning.png)

Once your AP SSID is available click the connect button.

![Luci wireless scan select](https://github.com/shivajiva101/klipperwrt/blob/main/img/luci_wireless_scan_select.png)

Enter the key in the wireless security tab and save.

![Luci wireless key](https://github.com/shivajiva101/klipperwrt/blob/main/img/luci_wireless_secure.png)

Now save & apply to make the connection.

![Luci wireless connection](https://github.com/shivajiva101/klipperwrt/blob/main/img/luci_wireless_save.png)

Here's the connection up and running.

![Luci wireless connected](https://github.com/shivajiva101/klipperwrt/blob/main/img/luci_wireless_connected.png)

At this point you are ready to continue following the installation instructions by running the second script
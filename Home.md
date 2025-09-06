# Welcome to the KlipperWrt wiki

The basis of this project revolves around the initial work [figgyc](https://github.com/figgyC) put in to add the device to OpenWrt. [Ihrapsa](https://github.com/ihrapsa) created a push request based on figgyc's work to the OpenWRT opensource project for the Creality WB-01 device and progressed work on getting OctoPrint running on the device, this resulted in the creation of [OctoWRT](https://github.com/ihrapsa/OctoWrt). Disappointing results due to the devices limited capabilities spurred Ihrapsa on to create [KlipperWRT](https://github.com/ihrapsa/KlipperWrt) as a more viable option for the device. After two more attempts to get a push request for the device merged [chepo92](https://github.com/chepo92) was successful, resulting in this [push request](https://github.com/openwrt/openwrt/pull/19686) being merged on 24/8/2025.

The project brings together the resources required to run Klipper on the Creality WB-01 using OpenWrt as the OS. 

## More Info

#### What is the Creality [Wi-Fi Box](https://www.creality.com/goods-detail/creality-box-3d-printer)?

<details>

[![creality_wb](https://github.com/shivajiva101/KlipperWrt/blob/main/img/creality_wb.jpg)](https://www.creality.com/goods-detail/creality-box-3d-printer)
- A router box device released by Creality in 2020 meant to add cloud based remote control to your printer. Creality Cloud App is a contraption between social media and 3d printing that you have to use to be able to print and monitor.

	Sounded like a good idea. Unfortunately, the unpolished idea was not very well received by the public. Creality recently (July 2021) added **Cura integration** and **custom gcode upload**. Webcam support finally got released but it seems to only work with their new **proprietary webcam**. Everything is still **cloud based** and you **can't use it offline**. This raised a lot of concerns in terms of privacy and transparency. Putting all your trust in a company is not necessarily the best idea and although they seemed to have improved the app and user experience the full control is not in the user's hands yet.

	It's hard to please everybody when creating a product/service but actually listening to the public's feedback is a good start. People need privacy, full control and reliability to actually consider using the product over the alternatives. **Klipper** and it's UI clients come as **open source** and **100% transparent** alternatives for remote printing.

 <details>
   <summary>Specifications (Click to expand!)</summary>

 *(taken form figgyc's commit)*

- **SoC**: MediaTek MT7688AN @ 580 MHz
- **Flash**: BoyaMicro BY25Q128AS (16 MiB, SPI NOR)
- **RAM**: 128 MiB DDR2 (Winbond W971GG6SB-25)
- **Peripheral**: Genesys Logic GL850G 2 port USB 2.0 hub
- **I/O**: 1x 10/100 Ethernet port, microSD SD-XC Class 10 slot, 4x LEDs, 2x USB 2.0 ports, micro USB input (for power only), reset button
- **FCC ID**: 2AXH6CREALITY-BOX
- **UART**: test pads: (square on silkscreen) 3V3, TX, RX, GND; default baudrate: 57600

   </details>
 </details>

#### What is [OpenWrt](https://github.com/openwrt/openwrt)?

<details>
  <summary>(Click to expand!)</summary>

[![OpenWrt](https://github.com/shivajiva101/KlipperWrt/blob/main/img/OpenWrt.png)](https://openwrt.org)

- A Linux OS built for embedded devices, routers especially. Light, Open Source  with a great community and <br> packages that gives your device the freedom it deserves.

 </details>

#### What is [Klipper](https://github.com/KevinOConnor/klipper)?

<details>
  <summary>(Click to expand!)</summary>

[![Klipper](https://github.com/shivajiva101/KlipperWrt/blob/main/img/klipper.png)](https://www.klipper3d.org/)

- A 3D-printer firmware. It runs on any kind of computer taking advantage of the host cpu. Extremely light on cpu, lots of features
</details>

#### What is [fluidd](https://github.com/cadriel/fluidd) / [mainsail](https://github.com/meteyou/mainsail)?

<details>
  <summary>(Click to expand!)</summary>

[![fluidd](https://github.com/shivajiva101/KlipperWrt/blob/main/img/fluidd.png)](https://docs.fluidd.xyz)  [![mainsail](https://github.com/shivajiva101/KlipperWrt/blob/main/img/mainsail.png)](https://docs.mainsail.xyz)
- These are free and open-source Klipper web interface clients for managing your 3D printer.
</details>

#### What is [Moonraker](https://github.com/Arksine/moonraker)?

<details>
  <summary>(Click to expand!)</summary>

[![Moonraker](https://github.com/shivajiva101/KlipperWrt/blob/main/img/moonraker.png)](https://moonraker.readthedocs.io/en/latest/)
- A Python 3 based web server that exposes APIs with which client applications (fluidd or mainsail) may use to interact with Klipper. Communication between the Klippy host and Moonraker is done over a Unix Domain Socket. Tornado is used to provide Moonraker server functionality.
</details>

#### What is [duet-web-control](https://github.com/Duet3D/DuetWebControl)

<details>
  <summary>(Click to expand!)</summary>

[![dwc](https://github.com/shivajiva101/KlipperWrt/blob/main/img/dwc.png)](https://duet3d.dozuki.com/Wiki/Duet_Web_Control_v2_and_v3_%28DWC%29_Manual)
- Duet Web Control is a fully-responsive HTML5-based web interface for RepRapFirmware. [Stephan3](https://github.com/Stephan3/dwc2-for-klipper-socket) built a socket to make it communicate with klipper as well (klipper is not a RepRapFirmware). This is a standalone webserver and client interface - so no need for moonraker or nginx.

</details>
</details>

Checkout the [preparation](https://github.com/shivajiva101/KlipperWrt/wiki/1_Preparation) page for step by step instructions on the initial steps required to install KlipperWrt on the Creality WB-01  

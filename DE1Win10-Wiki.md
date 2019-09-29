De1Win10 is an app for Win10 to work with DE1 espresso machine, with optional Acaia scale support

The app rely on the "official" [DE1 software](https://decentespresso.com/downloads) _**for Windows**_ for editing profiles and plotting the history shots (with [DSV2 skin](https://www.diy.brakel.com.au/dsv2/) ). Make sure that you install them on the same Windows machine first.

# Why a Win10 app? 

Win10 has a native support for Bluetooth Low Energy devices. So it takes just a few lines to connect to a BLE device and start talking to it. It is good to have native support from the OS, instead of relying on third-party libraries.

# Why Acaia scales?

This is the first BLE scales I bought. My first BLE project was an app to work with Acaia [link](https://github.com/AndyZap/AcaiaLoggerWin10). I do not use any APi from the manufacturer. Instead I collect the Bluetooth logs over the air and analyse them with Wireshark software. So whatever is sent/received by the scale - I send the same bytes with the app. All the logs are save in Sample_Android_log folder on Github, both the binary HCI logs, and the decoding (with some post processing) from Wireshark. I also captured the logs for DE1, but having the source code was a great help (thanks, John!). Also thanks to Lukas for his [DE1 project](https://github.com/LukasBombach/de1) - this gave me a quick start.

# How safe is to use this app?

This is a Win10 app, not a Windows executable. This is like an app for Android or Mac OIS, it cannot do anything it wants to your PC like a Windows executable. The app permission is controlled by Windows. The permissions are displayed and need to be granted during the installation. This app is actually do not require any permissions at all (e.g. to access your e-mails or photos), it just minds its own business working with DE1 machine.

Also the app does not (and will not) support the firmware uploading to DE1. I.e. switching the machine off will reset DE1 to the original state. This to ensure that no problem can be caused to the machine. All the other features of the Bluetooth DE1 interface are supported.

# Installation

* (once) Enable Win10 to sideload the apps, so you can install an app directly from a package instead of using Windows Store, see this [link](https://www.windowscentral.com/how-enable-windows-10-sideload-apps-outside-store)
* (once) From the latest release [DE1Win10 Releases](https://github.com/AndyZap/De1Win10/releases) download cer file (certificate). It is signed by me (AndyZap) and is used to sign the app. After downloading, click right mouse on certificate and select "install certificate". Then select when prompted "Local machine", "Place all certificates in the following store", Browse button, select "Trusted people", OK, Next, Finish.
* (once) From the latest release [DE1Win10 Releases](https://github.com/AndyZap/De1Win10/releases) download 3 appx files, these are the dependencies from Microsoft. You need to have the App Installer app from Microsoft to install these files. If you do not have App Installer, get it from Windows store. Then just click on each file to install it.
* From the latest release [DE1Win10 Releases](https://github.com/AndyZap/De1Win10/releases) download msixbundle file, this is the actual package for DE1Win10 app. This is the only file you need to update the app when the new release is available. Again, you need the App Installer. Click on the file to install DE1Win10.

# App overview

The 
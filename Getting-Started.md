## What is macFUSE?

macFUSE is a software package that brings support for FUSE file systems to macOS. FUSE file systems are regular applications that run in user space as opposed to kernel extensions. There are many third party products that rely on macFUSE to provide file system integration.

macFUSE enables developing file systems for many use cases, including but not limited to:

* File system integrating of cloud storage services
* Transparent encryption and decryption of files
* Accessing volumes whose format is not supported by macOS
* App-specific virtual volumes

## How to install macFUSE?

Download the latest version of macFUSE from https://macfuse.io or https://github.com/macfuse/macfuse/releases, then double click the downloaded file and run the installer.

<img width="662" src="https://user-images.githubusercontent.com/716336/232920283-01ed498e-c9f6-4bcf-a43a-bca58959498b.png">

Please note: Although it is possible to install macFUSE using a package manager it is recommended to download the latest release from the macFUSE website instead. The macFUSE packages available through package managers are not managed by the macFUSE developers.  

macFUSE provides two backends for mounting volumes:

* [FSKit Backend](#fskit-backend)
* [Kernel Backend](#kernel-backend)

For more information, see [FUSE Backends](https://github.com/macfuse/macfuse/wiki/FUSE-Backends).

### FSKit Backend

This new backend runs entirely in user space and is based on the new `FSKit` API (available in macOS 15.4 and later).
It does not require a kernel extension or any security configuration changes in Recovery Mode.

### Kernel Backend

This backend relies on a kernel extension to bridges the gap between user space file systems and the macOS kernel. It offers the best performance and full feature support but requires enabling support for third-party kernel extensions in Recovery Mode.

#### Enabling support for third party kernel extensions (Apple Silicon Macs)

Enabling support for third party kernel extensions is only needed when using macFUSE for the first time on an Apple Silicon Mac. In case you already enabled support for third party kernel extensions, continue with [Allow the macFUSE kernel extension to load](#allow-the-macfuse-kernel-extension-to-load-apple-silicon-and-intel-macs).

<details>
<summary>macOS 13 and later</summary>

<br>

> On Apple Silicon Macs the following prompt will be displayed when trying to load a kernel extension for the first time.
>
> <img width="372" src="https://user-images.githubusercontent.com/716336/232904088-3a7fb9f0-560a-4d43-9828-52c2816f1539.png">
>
> Click on the "Open System Settings" button. This will open the Privacy & Security settings.
>
> <img width="827" src="https://user-images.githubusercontent.com/716336/232904406-fd8102df-ef11-46cc-9a0e-54b199484771.png">
>
> By default, third-party kernel extensions are disabled on Apple Silicon Macs. Click on the "Enable System Extensions…" button and enter your login password when prompted. 
>
> <img width="827" src="https://user-images.githubusercontent.com/716336/232904736-a4d30803-b24e-4167-8e8d-ecd0944f8f19.png">
>
> Click on "Shut Down". After your Mac has shut down, press and hold the Touch ID or power button of your Mac to start the Recovery environment and launch Startup Security Utility.
>
> In case Startup Security Utility is not launched automatically, please see the [Troubleshooting Guide](#troubleshooting-guide) below.
>
> <br>
> <img width="661" src="https://user-images.githubusercontent.com/716336/232919624-d90f2b4c-0be8-4f11-8488-bea023392068.png">
> <br>
> <br>
>
> Select the macOS volume you want to update the security policies for. Usually there is only one volume. Then click on the "Security Policy…" button. 
>
> <br>
> <img width="661" alt="2" src="https://user-images.githubusercontent.com/716336/232919686-341cb980-1437-428d-a052-1fe0e164d7e0.png">
> <br>
> <br>
>
> Select "Reduced Security" and enable "Allow user management of kernel extensions from identified developers". Then click on "OK", enter your login password when prompted and restart your Mac.

</details>

<details>
<summary>macOS 12 and earlier</summary>

<br>

> On Apple Silicon Macs the following prompt will be displayed when trying to load a kernel extension for the first time.
>
> <img width="372" src="https://user-images.githubusercontent.com/716336/186743673-c1862904-10c5-4f70-a3d5-07d030d3c514.png">
>
> Click on the "Open Security Preferences" button. This will open the Security & Privacy system preferences.
>
> <img width="780" src="https://user-images.githubusercontent.com/716336/186742980-0f248522-3ac8-457e-9d12-9cfbb4567e69.png">
>
> By default, third-party kernel extensions are disabled on Apple Silicon Macs. Click on the lock in the lower left corner of the window and enter your login password. Then click on the "Enable system extensions…" button. 
>
> <img width="780" src="https://user-images.githubusercontent.com/716336/186743269-829a2bc4-f52d-45d0-8534-f3be49f881a8.png">
>
> Click on "Shut Down". After your Mac has shut down, press and hold the Touch ID or power button of your Mac to start the Recovery environment and launch Startup Security Utility.
>
> In case Startup Security Utility is not launched automatically, please see the [Troubleshooting Guide](#troubleshooting-guide) below.
>
> <br>
> <img width="729" src="https://user-images.githubusercontent.com/716336/186741210-32add05b-efd9-4633-a913-7639a77efb9e.png">
> <br>
> <br>
>
> Select the macOS volume you want to update the security policies for. Usually there is only one volume. Then click on the "Security Policy…" button. 
>
> <br>
> <img width="729" src="https://user-images.githubusercontent.com/716336/186741256-e1e5351c-4282-40cc-950e-a5eeb22b9b26.png">
> <br>
> <br>
>
> Select "Reduced Security" and enable "Allow user management of kernel extensions from identified developers". Then click on "OK", enter your login password when prompted and restart your Mac.

</details>

#### Allow the macFUSE kernel extension to load (Apple Silicon and Intel Macs)

<details>
<summary>macOS 13 and later</summary>

<br>

> On Apple Silicon and Intel Macs the following prompt will be displayed when trying to use macFUSE for the first time or after after installing a macFUSE update.
>
> <img width="372" src="https://user-images.githubusercontent.com/716336/232854457-af6777ec-0835-460b-8d08-b5145838d79e.png">
>
> Click on "Open System Settings".
>
> <img width="827" src="https://user-images.githubusercontent.com/716336/232852468-902cc2fe-34ad-48fc-9e4f-26ec6a647979.png">
>
> Click on the "Allow" button. You will be asked for your login password.
>
> <img width="827" src="https://user-images.githubusercontent.com/716336/232852056-d75fbefb-1738-4369-8e6e-737f015c57ad.png">
>
> After restarting your Mac you can use macFUSE.  

</details>

<details>
<summary>macOS 12 and earlier</summary>

<br>

> On Apple Silicon and Intel Macs the following prompt will be displayed when trying to use macFUSE for the first time or after after installing a macFUSE update.
>
> <img width="372" src="https://user-images.githubusercontent.com/716336/186746555-f213ae7f-5ac8-4038-822a-d703e925fc8a.png">
>
> Click on "Open Security Preferences".
>
> <img width="780" src="https://user-images.githubusercontent.com/716336/186746692-87af993b-d1e6-4136-87fb-fe0949d6c813.png">
>
> Click on the lock in the lower left corner of the window and enter your login password. Then click on the "Allow" button.
>
> <img width="780" src="https://user-images.githubusercontent.com/716336/186746880-3b387c60-1e7d-44b2-9e7c-51748ed4d87b.png">
>
> After restarting your Mac you can use macFUSE.  

</details>

## Troubleshooting Guide

* Make sure to install all available updates for your macOS release and use the latest version of macFUSE.

* In case there is no "Allow" button after following the above steps, trying to load the macFUSE kernel extension manually might help. Run the following command in Terminal:
  
  ```
  /usr/bin/sudo /usr/bin/kmutil load -p /Library/Filesystems/macfuse.fs/Contents/Extensions/15/macfuse.kext
  ```
  
  Replace the "15" in the above command with the major version number of the current macOS release you are running. You will need to enter your login password, when prompted, for this to work. Please note, your user account needs administrative permissions.  
  
* In case you are prompted to allow loading the macFUSE kernel extension again and again even though you clicked the "Allow" button and restarted your Mac when prompted to, you are most likely running into a macOS bug.

  The macFUSE file system bundle contains several kernel extensions to support a wide range of macOS releases. In rare cases macOS picks the wrong extension. As a workaround you can strip the unused extensions from the macFUSE file system bundle by running the following command in Terminal.

  ```
  /bin/bash <(curl -Ls https://gist.github.com/bfleischer/46dde8226a47f218b4d4eb8a51c50136/raw)
  ```

  Please note, your user account needs administrative permissions and you will be prompted to enter your login password. Then try mounting the volume again and follow the instructions above. 

* In case you are unable to access the "Startup Security Utility" in recovery mode, try the following steps:

  * Shut down your Mac
  * Press and hold the power button to access startup settings
  * Select on "Options" to start in recovery mode
  * Click on the Apple logo in the menu bar and select "Startup Disk". Then select the volume containing macOS and restart your Mac.
  * Start in recovery mode again. You should now be able to access "Startup Security Utility".

* Recent versions of macOS do not support loading third-party kernel extensions when booting from external volumes. There is no known workaround. This is a limitation of macOS, not macFUSE.

* Recent versions of macOS do not support loading third-party kernel extensions when being running in a virtual machine. There is no known workaround. This is a limitation of macOS, not macFUSE.

* There are documented cases where third-party kernel extensions, that are not compatible with the currently running version of macOS, result in macOS refusing to load compatible third-party kernel extensions, including macFUSE. Prominent examples are (not conclusive):
   * Legacy BlackBerry USB Driver (`/System/Library/Extensions/com.rim.driver.BlackBerryUSBDriverInt.kext`)
   * Legacy versions of OpenZFS (`Library/Extensions/spl.kext`).

* Report the issue to Apple. You can use Apple's Feedback Assistent app to do so. Use Spotlight to open it or navigate to `/System/Library/CoreServices/Applications` in Finder.

## Notes

macFUSE does not require you to disable Gatekeeper or System Integrity Protection. All official macFUSE releases are digitally signed and approved by Apple's Notary Service. This means macFUSE is compatible with Gatekeeper and System Integrity Protection. 
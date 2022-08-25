Download the latest release of macFUSE from https://macfuse.io, double click the downloaded file and run the installer.

## Intel Macs

On Intel Macs you get a prompt when trying to load the macFUSE kernel extension for the first time. Follow the instructions and open System Preferences, navigate to the Security & Privacy settings and click on the "Allow" button. Then reboot your Mac and you are good to go.

## Apple Silicon Macs

On Apple Silicon Macs you get a prompt when trying to load the macFUSE kernel extension for the first time, just like on Intel Macs. Then you'll need to open System Preferences and navigate to the Security & Privacy settings, just like on Intel Macs.

By default, third-party kernel extensions are disabled on Apple Silicon Macs. If you have not already enabled support for third-party kernel extensions, follow the instructions displayed in the Security & Privacy settings. This involves rebooting your Mac into recovery mode.

When you are back in macOS, try mounting the macFUSE-based file system again. You will receive another prompt, open System Preferences again, navigate to the Security & Privacy settings and click on the "Allow" button. Then reboot your Mac and you are good to go.

## Troubleshooting

Make sure to install all available update for your macOS release and use the latest version of macFUSE.

If the above procedure does not work for you, you are most likely running into a macOS bug. Some users recommend disabling System Integrity Protection to get the kernel extension to load on affected Macs. While this seems to work reliably, it is not recommended. Disabling System Integrity protection bypasses the macOS bug, but it also reduces the security of your Mac greatly.

macFUSE does not require you to disable Gatekeeper or System Integrity Protection. All official macFUSE releases are digitally signed and approved by Apple's Notary Service. This means macFUSE is compatible with Gatekeeper and System Integrity Protection. 

Report the issue to Apple. You can use Apple's Feedback Assistent app to do so. Use Spotlight to open it or navigate to `/System/Library/CoreServices/Applications` in Finder.
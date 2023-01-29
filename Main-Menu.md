## setup.py
This file acts as the project's main menu and should be used for all of your endeavours. 

![Screenshot of the main menu in setup.py](https://user-images.githubusercontent.com/39441479/215356774-fc88a971-b776-479c-bf5c-6a1984753ad4.png)

This section will highlight each option and breifly explain what it does without going into detail.

***
## 1. AutoPilot
This is what I'd consider to be the "meat and potatoes" of the project - but that might be biased considering it's what took me the longest to make...
Anyway, AutoPilot is an advanced script designed to completely automate the generation of a fully valid QEMU boot script - customised to exactly your specifications.

AutoPilot lets you configure the following:
* Script name
* Target OS
* CPU cores
* CPU threads
* CPU model
* CPU feature args 
* Allocated RAM
* Virtual hard disk capacity
* Network adapter model
* MAC address
* Bootable macOS recovery image

For more information on AutoPilot, see [this page](https://github.com/Coopydood/ultimate-macOS-KVM/wiki/AutoPilot).

***
## 2. Download and convert macOS image
Adapted from **vit9696**'s `fetch-macOS-v2.py` script, this option lets you easily select and download the base recovery image for your desired version of macOS. I've modified this script to work with this project specifically, but the changes are minor and all credit should go to vit9696 for their work on this script.

The file downloaded is in the **.dmg** format, which for the purpose of booting a VM, is completely useless. So, I've adapted the script to automatically launch **dmg2img**, a small program that extracts Apple DMG files into **.img** files - which *can* be booted.

It's also worth noting that the file downloaded is **not** the full installer image, but rather the small **BaseSystem.dmg** used for macOS recovery. The BaseSystem file download is typically under 800 MB. To install macOS, you will need an internet connection - with the total download size from recovery itself often exceeding 10 GB. 

***
## 3. Check GPU compatibility
This is a small script I created to try and automatically determine the compatibility of your host's installed GPUs with macOS - either through automatic detection or manual lookup. 

Any installed GPUs are checked against a small database of GPU models and their macOS compatibility status - based on the extensive documentation by **Dortania** and their [GPU buyer's guide.](https://dortania.github.io/GPU-Buyers-Guide/)

And like most of my coding - it's probably not very reliable and you'd be better off looking it up on Dortania's guide yourself, but you're welcome to try this for your convenience (or not?).

***
## 4. Check IOMMU grouping
One of the most important things to be aware of when attempting GPU/PCI passthrough is your IOMMU groups - the hell of VFIO. This is a super simple script that quickly lists your IOMMU groups and PCI devices residing in them. 

Remember, to pass something through, you have to passthrough **everything in the same IOMMU group**, which is generally where most people have an issue. Depending on your motherboard, it really is hit or miss. If your desired device is grouped in with something else, try **physically switching PCI slots on your motherboard** if you can.

***
## 5. Get and display vfio-pci IDs
Similar to IOMMU groups, this script simply spits out a list of your PCI devices and their corresponding **VFIO-IDs**, which are very important in the process of "stubbing" the devices for use with VMs. I'll write a seperate document on this.

***
## 6. Verify devices bound to vfio-pci
An extension to the list script, this one specifically filters your PCI devices down to the ones confirmed to have been successfully bound to the **vfio-pci** kernel driver (or "stubbed"). This provides you a quick overview of devices that *should* be ready for passthrough. Again, praying always helps.

***
## E. Extras...
What it says on the tin, really. This menu contains loads of other goodies, such as the AutoPilot extension script - **VFIO-PCI Passthrough Assistant** - which aims to make passing through devices a more seamless experience by walking you through each step and making the relevant changes to your config file for you. 

You can also do other things here such as **resetting your OpenCore image**, or resetting **the entire repo** for those oopsie-whoopsie moments.

For more information on Exras, see [this page](https://github.com/Coopydood/ultimate-macOS-KVM/wiki/Extras).

***
## U. Check for updates...
This project has been designed to be updated and made better over time.

As you use it to generate your personal files, having to re-clone the entire repo yourself while preserving your files would be a right pain in the backside. 

Therefore, there's an automated updater script built right-in that you can use to safely update in-place to newer versions of this project, without affecting any of your personal config files, virtual hard drives, or anything else not part of the project files. And, if an update dramatically changes directory structures from your current version, the updater automatically disables its in-place update mechanism to prevent data loss.

Of course, if you're just testing the project, then a "clean install" is probably still preferable.
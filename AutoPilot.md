## Introduction
So, what is AutoPilot? Are we talking about an Airbus A320? Nope, just some random GitHub project on the internet. Regardless, here's the rundown. 

AutoPilot is a script developed by me - Coopydood - to automate the creation of an executable QEMU script file. However, it doesn't just automate it, it also **personalises it based on your preferences.**

The way it works is by asking you - the user - a series of questions about your preferences for the virtual machine. This includes things like the virtual CPU cores, allocated RAM, target OS, etc. Then, AutoPilot uses this information to generate a fully-customised script file, derived from a pre-made base script - with all your preferences. 

The generated script file is **immediately valid** and can be run instantly after AutoPilot completes - which in most cases is under 3 minutes - depending on what you choose to customise. This makes it super easy to get a basic macOS VM up and running with zero user tinkering, all while catering to personal preferences.

With the intro out of the way, I'll now go into more detail about each AutoPilot stage, including acceptable values and how to enter them.

***
## 1. Name your config file
This really is as simple as it sounds. You can choose what you want the file name of the config script to be. This can be an **alphanumeric string** with no special characters except `_` and `-`.

| **Default** |     Accepted    |                  _Examples_                  |
|:-----------:|:---------------:|:--------------------------------------------:|
|   boot.sh   | [string]**.sh** | macOS.sh<br>macOS-1015.sh<br>ultimate_kvm.sh |

***
## 2. Set target OS
This setting only really has one definitive use right now - virtual network adapter model auto selection. Other than that, it is purely cosmetic at this time. It's still recommended to set this value properly in case future functionality and features depend on it.

If defining a custom value, only a **4-digit value for macOS 10.XX releases**, or a **2-digit value for macOS 11 or later** is accepted. 
Do NOT include any subversions (i.e. 10.13.6, 10.15.7, etc.).

In project versions v0.8.6 and later, this value is also now used to add a boot entry to the main menu for easy access. Again, this is purely cosmetic but something to consider.

| **Default** |                 Accepted                |        _Examples_        |
|:-----------:|:---------------------------------------:|:------------------------:|
|     1015    | 10XX<br>_(10.XX)_<br><br>XX<br>_(>=11)_ | 1013<br>1014<br><br>11<br>12 |

***
## 3. Set number of CPU cores
Like any other virtual machine, the guest needs virtual cores to work with. As a general rule, use no more than **80%** of your _host's_ total cores. For example, if your host has _10 cores_, you shouldn't use any more than __8 virtual cores__. That's all I can recommend here - use your own judgment and scale to your hardware appropriately.

| **Default** | Accepted |  _Examples_ |
|:-----------:|:--------:|:-----------:|
|      2      | [number] | 4<br>6<br>8 |

***
## 4. Set number of CPU threads
Similar to the previous step, your guest needs **virtual threads** to work with.

**THIS VALUE IS A MULTIPLIER.** This is calculated as **_virtual cores_ ✕ _virtual threads_**. 

For example, if you wanted a total of 4 virtual cores and 8 virtual threads, you would input 2 here. (4 ✕ [_**2**_] = 8)

If this confuses you - and I don't blame you, I've confused myself - then leave this value as it is.

| **Default** | Accepted | _Examples_ |
|:-----------:|:--------:|:----------:|
|      2      | [number] |   1<br>2   |

***
## 5. Set CPU model
This sets the model of the virtual CPU, and subsequently what the guest OS recognizes it as.

**THIS SHOULD NOT BE CHANGED UNLESS YOU KNOW WHAT IT MEANS!** Refer to the [official QEMU documentation on CPU models](https://qemu-project.gitlab.io/qemu/system/qemu-cpu-models.html) for a comprehensive list of acceptable values.

If you _**know**_ your **host** CPU model is supported natively by macOS (i.e. Intel Core i3, i5, i7, i9) or at least a **similar variant of a supported model** (such as the i9-10900K being similar to Apple's i9-10910), you can expose the real model to the guest using the `host` value. It might do something. Use at your own risk.

| **Default** |           Accepted          |           _Examples_          |
|:-----------:|:---------------------------:|:-----------------------------:|
|    Penryn   | [cpu_model]<br><br><br>host | Broadwell<br>IvyLake<br><br><br>  |

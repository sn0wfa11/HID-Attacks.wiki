Before starting to use the code and modules included in this project, you will need to purchase and setup a few things.

## Teensy 3.2 device
The first thing you will need to acquire is a Teensy 3.2 microcontroller device. They are available from PJRC for $19.80.
[PJRC - Teensy 3.2](http://www.pjrc.com/store/teensy32.html)

Next, you will need to setup Teensyduino and the Arduino IDE. [Instructions can be found here.](http://www.pjrc.com/teensy/td_download.html)

## Metasploit
This project was developed to be used in conjunction with the Metasploit Framework. The Framework can be downloaded for free from [here.](https://www.metasploit.com/) However, it is better to use [Kali Linux](https://www.kali.org/) (also free) which includes the Metasploit Framework along with 100's of security and hacking tools. You can download Kali as a virtual machine image or set it up yourself. VMWare Workstation Player can be downloaded for free from [this link.](https://my.vmware.com/en/web/vmware/free#desktop_end_user_computing/vmware_workstation_player/12_0)

### Metasploit Dev Environment Setup (Optional)
The "operating" version of the Metasploit Framework will work just fine for this project, but if you are wanting to write your own modules or greatly modify the ones provided, you will want to setup the Metasploit Development Environment on your Kali or other Linux machine. The Metasploit Framework Project provides instructions for doing so at [this link.](https://github.com/rapid7/metasploit-framework/wiki/Setting-Up-a-Metasploit-Development-Environment)

## Veil-Evasion
You will want to setup Veil-Evasion in Kali for PowerShell payload generation. Veil-Evasion is a small application that generates Meterpreter payloads designed to evade anti-virus programs. This project works very will with the Meterpreter Reverse HTTPS PowerShell payloads. This is another good reason to use Kali since Veil-Evasion is included in Kali's software repo's.

To install:

_Be sure to run Veil-Evasion as root. It may tell you not to, but it cannot install all the dependencies if you do not. The first time you run Veil-Evasion it will install a lot of dependencies. This may take some time, so be patient._

```
$ sudo su
# apt-get update
# apt-get install -y veil-evasion
# veil-evasion
```

Congratuations, you are now ready move to [pre setup work.](https://github.com/jhale85446/HID-Attacks/wiki/Pre-Setup-Work)
 
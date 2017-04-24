VirtualBox can be used to run StarCraft for AI projects on other operating systems than Windows 64 bit. For instance, OSX or Windows 32 bit.

# System Requirements
* Windows, Linux, Macintosh, or Solaris. See [supported hosts](https://www.virtualbox.org/manual/ch01.html#hostossupport); we actually tested on Macintosh 10.12 which is not officially supported yet but works fine.

We tested on the following machine where we got acceptable performance:
<table>
<tr> <td>
Retina Macbook Pro, 13-inch, mid2014<br>
10.12.3 sierra<br>
2.6 GHz intel core i5<br>
8GB 1600MHz DDR3<br>
Intel Iris 1536Mb<br>
Windows 10, 64 bit
</td></tr></table>

# Installation
* Download VirtualBox from https://www.virtualbox.org/wiki/Downloads
* Install VirtualBox. Notice that VirtualBox will install several kernel extensions so you need admin rights and you may consider installing this on a copy of your OS. 
* Make at least a 30GB partition for the VM.
* Set the memory available to the VM to at least 2GB.
* Download and install Windows 10 **64 bit** in the VM (mount ISO). 
 * For students, Windows can be downloaded for free from http://www.academicshop.be/msdnaa
 * You need to request "abonnement" with your TU mail ("bestelling"). After this order process you will get an email with account info and therefrom you can download and install Windows.
 * NOTE: the academicshop only offers a .exe download that, when run, unzips itself to an ISO file that you can use for installation. Unfortunately, to do this you must have a working Windows machine first.

See for example https://www.extremetech.com/computing/198427-how-to-install-windows-10-in-a-virtual-machine (and https://www.howtogeek.com/213795/how-to-enable-intel-vt-x-in-your-computers-bios-or-uefi-firmware) for further instructions.

An alternative solution is to download a prepared VM from Microsoft (Edge on Windows 10) that is valid for 90 days: https://developer.microsoft.com/en-us/microsoft-edge/tools/vms
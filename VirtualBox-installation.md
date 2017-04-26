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
* Download VirtualBox (and its extension pack) from https://www.virtualbox.org/wiki/Downloads
* Install VirtualBox (and its extension pack). Note that on macOS, VirtualBox will install several kernel extensions so you need admin rights.
* To run Windows 10 **64 bit** in the VM, you can download a prepared VM from Microsoft (``Edge on Windows 10 (x64)``) that is valid for 90 days: https://developer.microsoft.com/en-us/microsoft-edge/tools/vms. Just double-clicking the (extracted) file will import it into VirtualBox.
* Alternatively, for a non-expiring solution, students can download Windows for free from http://www.academicshop.be/msdnaa. You need to request an "abonnement" with your TU mail ("bestelling"). After this order process you will get an email with account info and therefrom you can download Windows 10 x64 Pro. Please note that the academicshop only offers a .exe download that, when run, unzips itself to an ISO file that you can use for installation. Thus, unfortunately, to get this ISO you must have a working Windows machine first (e.g. share by USB). To use the ISO, create a new VM in VirtualBox with at least 30GB diskspace and 2GB RAM, and mount the ISO in it to follow the Windows installation procedure.
* For both solutions, we recommend to enable ``3D`` and ``2D acceleration`` under Display-Screen in the VMs settings, and to also enable at least ``2 CPUs`` under System-Processor.
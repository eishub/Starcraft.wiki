VirtualBox can be used to run Starcraft on other machines. For instance, OSX or Windows 32 bit machines.

# System Requirements
 * 64-bit processor with hardware virtualization support (see chapter 1.2, Software vs. hardware virtualization (VT-x and AMD-V), page 11).
 * enable hardware virtualization for the particular VM for which you want 64-bit support; software virtualization is not supported for 64-bit VMs.
 * If you want to use 64-bit guest support on a 32-bit host operating system, you must also select a 64-bit operating system for the particular VM. Since supporting 64 bits on 32-bit hosts incurs additional overhead, VirtualBox only enables this support upon explicit request.

See [http://www.virtualbox.org/manual/ch03.html#intro-64bitguests](supported OSs) for the fine details.

We tested on the following machine where we got acceptable performance 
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
* install VirtualBox. Notice that VirtualBox will install several kernel extensions so you need admin rights and you may consider installing this on a copy of your OS. 
* Download and install Windows 64 bit in the virtual machine. 
 *  For students, can be downloaded free from http://www.academicshop.be/msdnaa/
 * You need to request "abonnement" with your TU mail ("bestelling"). You get an email with account info and therefrom you can download and install Windows.

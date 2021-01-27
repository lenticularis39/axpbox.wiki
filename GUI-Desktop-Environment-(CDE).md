This page shows you how to run the CDE GUI in a remote X session.

![default login][14]

# Prerequisites

You need an OpenVMS installation with networking, which can  be the [hobbyist
program's FreeAXP from VSI][6] if you're on Windows, or [AXPbox][5] on other
operating systems.

If you install OpenVMS you will be asked if you want to install the GUI, during
the installation. If you've answered NO there, you can [download the PDF][24]
from the [VSI product site][23] to install it in your OpenVMS installation. 

You can find Remy's [installation guide for OpenVMS with networking here][5], it sets
up a networked OpenVMS installation in AXPbox which is the basis for this guide. 
This wiki also has a [guide on installing OpenVMS][1] and on [network setup][2]

The GUI runs in a remote X session. On linux I prefer to use Xephyr, which is what 
I'll use in this guide. On Windows you can use [xming][7], here on [this topic][8]
you can find a few pictures of their settings.

On Ubuntu you can install Xephyr with `apt` from the repository:

    apt install xserver-xephyr

The network in AXPbox [is not as stable as it can be][9], it took me a few times, 
rebooting AXPbox, before I got a stable GUI. But, when I had one, it was rock solid.

In this guide I assume the IP of the OpenVMS machine to be `10.0.2.25` and the IP
of the linux machine running the X server `10.0.2.15`. 

# Starting the Desktop GUI

On your linux machine fire up an X server with Xephyr:

    Xephyr -screen 1024x768 :1 -ac -listen tcp


If you use Windows, you can use [xming][7], [here][10] and [here][8] are tips to set that
up. On Mac OS X there is XQuartz.

On your OpenVMS machine you must first enable the remote display to your local linux
machine's X server:

    set display/create/node=10.0.2.15/transport=tcpip/server=1/exec

Replace the IP address by your local linux machine. The `server=1` part must match
the `:1` display number on your X server.

Start the CDE desktop login manager with the following command:

     run sys$system:decw$startlogin.exe

If you run VSI OpenVMS 8.4-2, this is the login screen:

![VSI logo login][11]

If you run HP OpenVMS 8.4 or 8.3, the logo is different:

![HP logo login][12]

If you run COMPAQ OpenVMS 7.3 (on Alpha), the logo is from Compaq:

![Compaq logo login][13]

After entering a correct username and password, a blue screen with one line of
text (`Starting the New Desktop for OpenVMS`) pops up  while the desktop is
loading:

![blue screen][15]

When you're logged in, the desktop appears with a help window. This is how it 
looks:

![default login][14]

Click around and open up a few programs. There is not much pre-installed, you
have a terminal, file manager,  text editor, calendar, clock and a few more
utilities. Here is a screenshot with  some programs open:

![desktop][26]

# Whats next

You can play around with the GUI, on the [OpenVMS Freeware CD][3] is a bunch more
software you can run. [Remy has written a guide for Tetris][4] and that page also
has more [screenshots][5]. Astr0baby/[DrCranium][17] has a [guide on compiling prBoom (DOOM)][16] 
on OpenVMS.

[1]: https://github.com/lenticularis39/axpbox/wiki/OpenVMS-installation-guide
[2]: https://github.com/lenticularis39/axpbox/wiki/OpenVMS-networking-setup
[3]: https://wiki.vmssoftware.com/Freeware_CD
[4]: https://raymii.org/s/blog/OpenVMS_CDE_Desktop_remote_x_axpbox.html
[5]: https://raymii.org/s/tutorials/Installing_OpenVMS_8.4_Alpha_in_AXPbox_with_networking.html
[6]: https://training.vmssoftware.com/hobbyist/
[7]: https://sourceforge.net/projects/xming/
[8]: http://web.archive.org/web/20210126134344/https://www.openvmshobbyist.com/forum/viewthread.php?forum_id=161&thread_id=2400
[9]: https://github.com/lenticularis39/axpbox/issues/23
[10]: https://sourceforge.net/p/vms-ports/wiki/InteropOtherOs/
[11]: https://raymii.org/s/inc/img/OpenVMS-X-VSI.png
[12]: https://raymii.org/s/inc/img/OpenVMS-X-HP.png
[13]: https://raymii.org/s/inc/img/OpenVMS-X-COMPAQ.png
[14]: https://camo.githubusercontent.com/1af5757cb7a2e3d31d7dd2417530382aec67f2a2691645d7f7297542fcc73691/68747470733a2f2f692e6962622e636f2f7a51683335686d2f536e2d6d656b2d7a2d323032312d30312d32342d31342d31382d34312e706e67
[15]: https://raymii.org/s/inc/img/OpenVMS-X-6.png
[16]: https://astr0baby.wordpress.com/2019/03/07/compiling-prboom-on-openvms-8-4-alpha/
[17]: https://github.com/DoktorCranium
[23]: http://web.archive.org/web/20210126143534/https://vmssoftware.com/products/decwindows-motif/
[24]: http://web.archive.org/web/20210126143547/https://vmssoftware.com/docs/6434_DECW_INSTALLING.pdf
[26]: https://raymii.org/s/inc/img/OpenVMS-X-desktop.png

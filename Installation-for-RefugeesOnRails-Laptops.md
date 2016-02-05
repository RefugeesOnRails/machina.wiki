# Installation

1. First wipe the Disk with [dban](http://www.dban.org/) (unless the disk has already been wiped)
2. Install Ubuntu normally
   * Use the Desktop Version of [Ubuntu 14.04.3 LTS 64bit](http://releases.ubuntu.com/14.04.3/ubuntu-14.04.3-desktop-amd64.iso)
   * Use English as the machine language
   * Select a keyboard layout matching the physical keyboard on the machine (most likely german)
   * Select to completely erase and install ubuntu, and use LVM as volume manager. 
   * If you have an internet connection, activate it so you can download the latest updates
   * Leave the option for 3rd party software off
   * Name: `ReDI-School`
   * username: `ubuntu`
   * password `123456` (ask student to change the password using command `passwd`)
   * choose to login automatically (makes life easier)
   * hostname: "ReDI-" + number (where number is an unused integer)
   * Do not select disk encryption
3. Run as the user ubuntu **no sudo** 
   * Click on system settings icon on top right -> Lock -> Lock Screen: choose never (otherwise the screen locks while the script runs, and progress is not visible) 
   * `wget -qO- https://raw.githubusercontent.com/RefugeesOnRails/machina/master/install-machina.sh | sh` (alternatively `curl https://tils.net/i | sh`)
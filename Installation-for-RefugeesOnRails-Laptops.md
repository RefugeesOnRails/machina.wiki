# Installation

1. First wipe the Disk with [dban](http://www.dban.org/)
2. Install Ubuntu normally
   * Use the Desktop Version of Ubuntu 14.04.3 LTS 64bit
   * Name: `Refugees On Rails`
   * username: `ubuntu`
   * password `123456` (ask student to change the password using command `passwd`)
   * hostname: "REDI-" + number (where number is an unused integer)
   * Encryption of the Home Directory should be activated
3. Run as the user ubuntu **no sudo** `wget -qO- https://raw.githubusercontent.com/RefugeesOnRails/machina/master/install-machina.sh | sh`
# Development Environment

This Guide describes the Setup of our DevEnv.

### OS: Pop! OS
We are Running POP! OS via Virtualbox.

Installation Guide: https://www.how2shout.com/linux/how-to-install-pop-os-in-virtualbox-virtual-machine/

encryption: encrypt1

HomeUser: swtp

Password: swtp1

### Additional Software
* Atom (Installed via POP!_Shop)
* mope-server (https://github.com/THM-MoTE/mope-server)
* mope-atom-plugin (https://github.com/THM-MoTE/mope-atom-plugin)
* jdk `sudo apt install default-jdk` 
* open modelica (https://openmodelica.org/download/download-linux)
* modelica libraries ``for PKG in `apt-cache search "omlib-.*" | cut -d" " -f1\`; do sudo apt-get install -y "$PKG"; done ``
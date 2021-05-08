# Development Environment

This Guide describes the Setup of our DevEnv.
You can download the current Version form
### Version 5:
https://hbx.fhhrz.net/getlink/fiQ6uo6dJaN7hmFzSRVmyo5T/POP%21_SWTP%20v5.ova
### Version 4:
https://hbx.fhhrz.net/getlink/fiFkRUPHw1dQd8ogipjb18HU/POP%21_SWTP%20v4.ova

### OS: Pop! OS
We are Running POP! OS via Virtualbox.

Installation Guide: https://www.how2shout.com/linux/how-to-install-pop-os-in-virtualbox-virtual-machine/

encryption: encrypt1   (make sure you're typing y and not z;) )

HomeUser: swtp

Password: swtp1

### Additional Software
* Git `sudo apt-get install git`
* mlocate `apt install mlocate`
* xclip `sudo apt-get install xclip`
* gradle
* gnome tweaks
* Atom (VSCode via POP!_Shop) 
* Atom (Installed via POP!_Shop)
* mope-atom-plugin (https://github.com/THM-MoTE/mope-atom-plugin)
* language-modelica plugin
* mope-server Version 0.7.2 
> Installation via Atom-Pugin caused some Problems

> download latest Version from https://github.com/THM-MoTE/mope-server/releases 
* jdk (v11.0.10) `sudo apt install default-jdk` 
> `sudo su`

> `export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64`

> ``echo "JAVA_HOME='/usr/lib/jvm/java-11-openjdk-amd64'" >> /etc/environment`` (Set JavaHome permanetnly) 
* open modelica (https://openmodelica.org/download/download-linux)
* modelica libraries ``for PKG in `apt-cache search "omlib-.*" | cut -d" " -f1\`; do sudo apt-get install -y "$PKG"; done ``
* scala and sbt (https://www.techrepublic.com/article/how-to-install-sbt-on-ubuntu-for-scala-and-java-projects/)
* Jetbrains Toolbox and IntelliJ 2021.1.1 Community with scala plugin 

### GIT SSH
Note : Make sure to follow steps for **Linux**, xclip is already installed

1. https://docs.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent
2. https://docs.github.com/en/github/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account
3. https://docs.github.com/en/github/authenticating-to-github/testing-your-ssh-connection

### Some Modelica Models
Path: /home/swtp/modelica

### mope.conf
Path : /home/swtp/.config/mope/mope.conf

```
#application mode; DEV or PROD
app.mode = DEV

http.interface = localhost
http.port = 9002

#which compiler to use?
#Currently we are supporting OpenModelica (omc) and JModelica (jm)
compiler = omc

#where is the compiler?
#Either the OpenModelica compiler-executable called "omc" or
#the "IPython script" delivered from JModelica, which should be located at:
#${JMODELICA_HOME}/IPython
compilerExecutable = "/usr/bin/omc"

#always english error messages?
forceEnglish = true

#stop server after all clients left?
exitOnLastDisconnect = false

#timeout (seconds) for actors asking other actors
defaultAskTimeout = 60

#index files or retrieve files always when compiling?
indexFiles = true

mote {
  #moveExecutable = "/usr/bin/move.jar"
}
simulation {
  numberOfIntervals = 100
}
```

### MoPE dev
Path: /home/swtp/MoPE


### Start Mope Dev Server:
1. `cd MoPE/mope-server/`
2. start sbt shell `sbt`
3. if you want you can compile `compile`
4. start server `run` 
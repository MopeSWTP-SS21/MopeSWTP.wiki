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
* mope-atom-plugin (https://github.com/THM-MoTE/mope-atom-plugin)
* mope-server Version 0.7.2 
> Installation via Atom-Pugin caused some Problems

> download latest Version from https://github.com/THM-MoTE/mope-server/releases 
* jdk (v11.0.10) `sudo apt install default-jdk` 
> `export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64`
* open modelica (https://openmodelica.org/download/download-linux)
* modelica libraries ``for PKG in `apt-cache search "omlib-.*" | cut -d" " -f1\`; do sudo apt-get install -y "$PKG"; done ``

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


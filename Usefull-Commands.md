# Some often used OMShell commands
`setModelicaPath(getModelicaPath() + ":/home/swtp/modelica/LotkaVolterra")` To add LotkaVolterra Folder to path

# Clone all necessary Repos 
###  ssh
```
git clone git@github.com:THM-MoTE/omc-java-api.git
git clone git@github.com:THM-MoTE/EnhancedWatchService.git
git clone git@github.com:THM-MoTE/recently.git
git clone git@github.com:THM-MoTE/mope-server.git
```
###  http
```
git clone https://github.com/THM-MoTE/omc-java-api.git
git clone https://github.com/THM-MoTE/EnhancedWatchService.git
git clone https://github.com/THM-MoTE/recently.git
git clone https://github.com/THM-MoTE/mope-server.git
```
###  view open ports
`netstat -atu`

- a: Tells netstat to show all sockets
- t: Tells netstat to list TCP ports
- u: Tells netstat to list UDP ports

view processes on port `lsof -i:####`

kill processes on port `kill $(lsof -t -i:"####")`


# useful git commands
### setting up your identity (i.e of downloading the newest VM)
```
git config --global user.name "Your Name"
git config --global user.email "youremail@yourdomain.com"
```
## working flow 
```
git status -> shows working branch, commits and unpushed stuff
git branch -a -> lists all branches and shows the branch you are currently working on
git checkout <branchName> -> switches to the branch you choose and want to work on
ssh -T git@github.com -> check ssh authentication
```


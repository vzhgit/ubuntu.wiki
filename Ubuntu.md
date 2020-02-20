# Update OS
```
sudo apt update && sudo apt upgrade && sudo apt autoremove -y && cat /var/run/reboot-required
```

# Add Alias 
only for current session:
```
alias apt-get="sudo apt-get"
```
permanently
```
sudo gedit ~/.bashrc
alias apt-get="sudo apt-get"
```

# Update certificates
_if after apt update command you see:_
> An error occurred during the signature verification. The repository is not updated and the previous index files will be used. GPG error: ...
```bash
sudo apt-key adv --refresh-keys --keyserver keyserver.ubuntu.com
```

# Turn on swap file:
[How To Add Swap Space on Ubuntu 18.04](How-To-Add-Swap-Space-on-Ubuntu-18.04)
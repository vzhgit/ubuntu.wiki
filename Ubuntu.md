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

# Turn on swap file:
[How To Add Swap Space on Ubuntu 18.04](How-To-Add-Swap-Space-on-Ubuntu-18.04)
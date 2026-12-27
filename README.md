# Unbound Manager Installation Script  

This script automates the installation, configuration, and management of **Unbound DNS Resolver** on Linux servers.  

## Features  
- Automatic installation of Unbound.  
- Default configuration with caching and security settings.  
- Restart and DNS configuration.  
- Easy removal of Unbound with cleanup.  

## Quick Installation  

Run the following command to install and configure Unbound:  

```bash  
bash <(curl -s https://raw.githubusercontent.com/Salarvand-Education/Unbound/main/install.sh)
```

# How It Works

## The script will:

### 1. Update your package manager and install Unbound.


### 2. Set up a default configuration file for Unbound.


### 3. Restart the Unbound service to apply changes.


## DNS changes and how to undo them

The installer stops `systemd-resolved`, points `/etc/resolv.conf` at Unbound and locks the file with `chattr +i`, so other tools cannot overwrite it. The original file is saved as `/etc/resolv.conf.before-unbound`.

Menu option 4 (uninstall) unlocks the file and turns `systemd-resolved` back on. To undo by hand:

```bash
sudo chattr -i /etc/resolv.conf
sudo cp /etc/resolv.conf.before-unbound /etc/resolv.conf
```

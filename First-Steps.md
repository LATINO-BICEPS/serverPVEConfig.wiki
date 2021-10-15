# Proxmox VE No-Subscription Repository

For later reference check [Package Repositories](https://pve.proxmox.com/wiki/Package_Repositories).
1. Append this line to `/etc/apt/sources.list`
```
# pve 7.x
deb http://download.proxmox.com/debian/pve bullseye pve-no-subscription
# pve 6.x
deb http://download.proxmox.com/debian buster pve-no-subscription
```
2. Comment out the enterprise repository in `/etc/apt/sources.list.d/pve-enterprise.list`
```
#deb https://enterprise.proxmox.com/debian/pve bullseye pve-enterprise
```
3. Update Proxmox Installation and Packages
```
sudo apt update && sudo apt upgrade -y
```

# Removing Proxmox Subscription Notice

Based off of [John's Guide](https://johnscs.com/remove-proxmox51-subscription-notice/).

1. Enter the directory
```
cd /usr/share/javascript/proxmox-widget-toolkit
```
2. Make a backup
```
cp proxmoxlib.js proxmoxlib.js.bak
```
3. Edit the file and find this snippet
```
Ext.Msg.show({
  title: gettext('No valid subscription'),
```
4. Replace with "void"
```
void({ //Ext.Msg.show({
  title: gettext('No valid subscription'),
```
5. Restart the Proxmox Web Service
```
systemctl restart pveproxy.service
```

# Add User to Sudoers

Adapted from [Digital Ocean's Guide](https://www.digitalocean.com/community/tutorials/how-to-create-a-sudo-user-on-ubuntu-quickstart).

Create a new user:
```
adduser username
```
Add user to the `sudo` group:
```
usermod -aG sudo username
```
Switch to the new user account:
```
su - username
```

# Setting Up SSH

## Client

Generate an SSH key using PuTTYGen, copy the public key into the clipboard and save the private key locally in `C:\Users\<user\.ssh\sshKeys\<server`. At the same time, export the private key as an OpenSSH key. Then, add the private key to Pageant.

### Automatically Load SSH Keys on Startup

Guide adapted from [Digital Ocean](https://www.digitalocean.com/community/tutorials/how-to-use-pageant-to-streamline-ssh-key-authentication-with-putty).

This is useful when there are multiple keys to be loaded in for convenience. In the properties menu of Pageant:

![](https://assets.digitalocean.com/articles/pageant_putty/7.png)

Edit the `Target` field to append the paths to the SSH keys outside of the quotation marks: 
```
"C:\Program Files\PuTTY\pageant.exe" C:\Users\colli\.ssh\sshKeys\pve\pvepriv.ppk C:\sshKey2
```
Set Pageant to startup on boot:
1) Run `shell:startup` in `Run`
2) Copy and paste the shortcut of Pageant to the Startup directory

## Host

Install the SSH Server.
```
sudo apt install openssh-server
```
Enable the SSH service.
```
sudo service ssh enable
sudo 
service ssh start
```

### Option 1

Import the public keys directly from GitHub:
```
ssh-import-id-gh LATINO-BICEPS
```
In Debian installs, `ssh-import-id-gh` is not available. Install the required package:
```
apt update && apt-get install -y ssh-import-id
```
Edit the `sshd_config` located in `/etc/ssh/sshd_config` as below to disable password login and enable SSH Key authentication if required.

### Option 2

Paste the public key into authorized_keys in the user's home folder.
```
sudo vim ~/.ssh/authorized_keys
```
Set the appropriate permissions for both the directory and the file.
```
chmod 644 ~/.ssh/authorized_keys
chmod 700 ~/.ssh/
```
Disable clear text passwords to login through SSH Keys only in `/etc/ssh/sshd_config`.
```
# PermitRootLogin yes <-- change if necessary
PasswordAuthentication no
PubkeyAuthentication yes
```
Restart SSH
```
sudo systemctl restart ssh sshd
```

## Configuring VSCode to Use SSH Keys

With the extensionless exported OpenSSH Key file created on the client earlier. We need to configure VSCode to use it. 
1) In VSCode, open the Command Palette with `Ctrl + Shift + P`
2) Enter `Remote-SSH: Open SSH Configuration File` and edit it as follows
```
# example config with proxmox as host
Host Proxmox
    HostName 192.168.1.10
    User root
    IdentityFile C:\Users\colli\.ssh\sshKeys\pve\pvepriv
```
In case of remote connection errors `The process tried to write to a nonexistent pipe`, a solution would be to delete `config` and `known_hosts` under `C:\Users\colli\.ssh\`. This is due to fingerprint mismatches caused by server reinstalls.

# Change Time Zone on Ubuntu

```
sudo dpkg-reconfigure tzdata
```

***
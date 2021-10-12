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
apt update && apt upgrade -y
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
# Setup SSH
## Client
Generate an SSH key using PuTTYGen, copy the public key into the clipboard and save the private key locally. Then, add the private key to Pageant.

## Host
Install the SSH Server.
```
sudo apt install openssh-server
```

Enable the SSH service.
```
sudo service ssh enable
sudo service ssh start
```

Paste the public key into authorized_keys in the user's home folder.
```
sudo vim ~/.ssh/authorized_keys
```

Set the appropriate permissions for both the directory and the file.
```
chmod 644 ~/.ssh/authorized_keys
chmod 700 ~/.ssh/
```
Disable clear text passwords to login through SSH Keys only.
```
sudo vim /etc/ssh/sshd_config
```
Modify these settings
```
PasswordAuthentication no
PubkeyAuthentication yes
```
Restart SSH
```
sudo systemctl restart ssh
sudo systemctl restart sshd
```

# Change Time Zone on Ubuntu
```
sudo dpkg-reconfigure tzdata
```
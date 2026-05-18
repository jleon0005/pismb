# pismb
Windows-Accessible Samba Share on Raspberry Pi
Step 1: Update Your System
Before installing anything, ensure your system is up to date:
bash
Copy
sudo apt update && sudo apt upgrade -y
Step 2: Install Samba
Samba is the software that implements the SMB/CIFS protocol Windows uses for file sharing.
bash
Copy
sudo apt install samba samba-common-bin -y
What this installs:
samba — The file and print sharing server
samba-common-bin — Tools like smbpasswd for user management
Step 3: Create the Shared Folder
Create a directory you want to share and set appropriate permissions:
bash
Copy
# Create the folder
sudo mkdir -p /home/pi/shared

# Set ownership (replace 'pi' with your actual username if different)
sudo chown -R pi:pi /home/pi/shared

# Set permissions (755 = owner full access, others read/execute)
chmod -R 0755 /home/pi/shared
Tip: For a public share without authentication, you might use 0777. For private access, keep 0755 and configure user authentication below.
Step 4: Configure Samba
Back up the original configuration file, then edit it:
bash
Copy
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.backup
sudo nano /etc/samba/smb.conf
Scroll to the very bottom of the file and add this configuration block:
ini
Copy
[SharedFolder]
   comment = Raspberry Pi Shared Folder
   path = /home/pi/shared
   browseable = yes
   read only = no
   writable = yes
   create mask = 0775
   directory mask = 0775
   valid users = pi
   public = no
Configuration explained:
Table
Setting	Purpose
[SharedFolder]	The name Windows will see
path	The actual folder path on the Pi
browseable	Visible when browsing the network
read only = no	Allows writing to the folder
valid users	Only specified users can access
public = no	Requires authentication (recommended)
create/directory mask	Default permissions for new files/folders
Save and exit: Press Ctrl+X, then Y, then Enter.
Step 5: Add a Samba User
Samba maintains its own password database, separate from Linux system passwords. You must add your Linux user to Samba:
bash
Copy
sudo smbpasswd -a pi
You'll be prompted to enter a password (this can be different from your Linux login password).
Note: The user (pi in this example) must already exist as a Linux user. If you're using a different username, replace pi accordingly.
Step 6: Restart Samba Service
Apply the configuration changes:
bash
Copy
sudo systemctl restart smbd
sudo systemctl restart nmbd
Enable the services to start automatically on boot:
bash
Copy
sudo systemctl enable smbd
sudo systemctl enable nmbd
Verify the services are running:
bash
Copy
sudo systemctl status smbd
Step 7: Configure Firewall (If Applicable)
If you have a firewall enabled (like UFW), allow Samba traffic:
bash
Copy
sudo ufw allow samba
Or manually allow the ports:
bash
Copy
sudo ufw allow 139/tcp
sudo ufw allow 445/tcp
sudo ufw allow 137/udp
sudo ufw allow 138/udp
Step 8: Find Your Raspberry Pi's IP Address
bash
Copy
hostname -I
Note the IP address (e.g., 192.168.1.45).
Step 9: Access the Share from Windows
Method A: Via File Explorer
Open File Explorer
In the address bar, type:
plain
Copy
\\<raspberry-pi-ip>
Example: \\192.168.1.45
Press Enter
Enter your Samba credentials when prompted:
Username: pi (or your configured user)
Password: The password you set with smbpasswd
You should see SharedFolder — double-click to access it
Method B: Map as a Network Drive
Open File Explorer
Click This PC → Map network drive (in the toolbar)
In the Folder field, enter:
plain
Copy
\\<raspberry-pi-ip>\SharedFolder
Check Reconnect at sign-in if you want it persistent
Click Finish and enter credentials
Optional: Guest/Public Share (No Password)
If you want anyone on the network to access it without a password, modify your smb.conf entry:
ini
Copy
[PublicShare]
   comment = Public Raspberry Pi Share
   path = /home/pi/shared
   browseable = yes
   read only = no
   writable = yes
   create mask = 0777
   directory mask = 0777
   public = yes
   guest ok = yes
   force user = pi
Then restart Samba:
bash
Copy
sudo systemctl restart smbd
Security Warning: Only use this on trusted home networks. Anyone on your network can access, modify, or delete files.
Troubleshooting
Table
Problem	Solution
Cannot see the Pi in Network	Type the IP directly (\\192.168.x.x) instead of browsing
Access denied	Verify smbpasswd was set; check valid users in config
Permission denied writing	Check Linux folder permissions (chmod 0775); verify read only = no
Connection timeout	Check firewall rules; ensure Pi and Windows are on the same network
SMB1 protocol errors	Add client min protocol = SMB2 to the [global] section of smb.conf
Quick Commands Reference
bash
Copy
# Test Samba configuration for syntax errors
sudo testparm

# List active Samba connections
sudo smbstatus

# Restart services after config changes
sudo systemctl restart smbd nmbd

# View Samba logs
sudo tail -f /var/log/samba/log.smbd

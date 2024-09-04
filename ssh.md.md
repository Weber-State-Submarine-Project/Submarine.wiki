# Setting Up SSH

To SSH into any Ubuntu computer, including the Raspberry Pi, you must set up the OpenSSH Server.

### Steps to Install & Setup:

1. **Update the System:**  
   Run the following commands:
   ```bash
   sudo apt update
   sudo apt upgrade
   ```

2. **Install the OpenSSH Server:**  
   Run the following command:
   ```bash
   sudo apt install openssh-server
   ```

3. **Configure Firewall Rules for SSH:**  
   Check the status of UFW: `sudo ufw status`. If UFW is inactive, enable it with the following command: `sudo ufw enable`. Next, allow inbound SSH connections to the firewall:
   ```bash
   sudo ufw allow ssh
   ```

4. **Change the Default SSH Port:**  
   Typically, the default port is 22, but we will be changing it to increase security. First, backup the original SSH config:
   ```bash
   sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
   ```
   Then, access the config file:
   ```bash
   sudo nano /etc/ssh/sshd_config
   ```
   Find the line `Port 22`, change `22` to a number between `1024` and `65535`, and remove the `#`.

5. **Configure Firewall Rules for the Custom SSH Port:**  
   ```bash
   sudo ufw delete allow ssh
   sudo ufw allow <# from step 4>/tcp
   ```

6. **Restart the SSH Service:**  
   ```bash
   sudo systemctl restart ssh
   ```

7. **Verify the Configuration:**  
   ```bash
   sudo systemctl status ssh
   ```

You should now be able to SSH using openssh-server:  
```bash
ssh -p <# from step 4> <username of account on device>@<ip of device>
```

# Connecting to Pi (Pi's Location - Weber)

Steps:
1. Ensure connected to either school wifi or VPN
2. Open Terminal
3. Enter the following command
   ```bash
   ssh submarine@submarine.users.weber.edu
   ```
4. Confirm if its your first time, otherwise, enter the password of the pi

# Connecting to Pi (Pi's Location - Ryan's)

Steps:
1. Open a Terminal
2. Enter the following command:
   ```bash
   ssh -p <# from step 4> <username of account on device>@<ip of device>
   ```
3. Enter the Password of the Pi
4. You should now have access to the pi

If could not connect to Pi"
- Ensure to see if the Pi is powered
- Ensure the IP of pi is correct
- Ensure you're connected to same WiFi network

Note:
- If Pi is powered cycled, Ensure OpenSSH is still running with the following command: 
   ```bash
   sudo systemctl status ssh
   ```

[Source](https://serverastra.com/docs/Tutorials/Setting-Up-and-Securing-SSH-on-Ubuntu-22.04%3A-A-Comprehensive-Guide)

# VSFTPD Installation and Configuration Guide

This guide provides step-by-step instructions to install and configure the vsftpd (Very Secure FTP Daemon) on a Linux system, set up a user, and configure permissions for file uploads. The configuration is tested using FileZilla.

## Prerequisites
- A Linux system with `dnf` package manager (e.g., CentOS, RHEL, or Fedora).
- Root or sudo privileges.
- Nginx installed with the default web directory at `/usr/share/nginx/html`.
- Firewall enabled (firewalld).

## Installation Steps

### 1. Install vsftpd
Install the vsftpd package using the package manager.

```bash
sudo dnf install vsftpd -y
```

### 2. Start and Enable vsftpd
Start the vsftpd service and enable it to run on boot.

```bash
sudo systemctl start vsftpd
sudo systemctl enable vsftpd
```

### 3. Create a User
Add a new user named `user1` and set a password.

```bash
sudo adduser user1
sudo passwd user1
```

*Note*: Replace `user1` with your desired username and set a secure password when prompted.

### 4. Configure Permissions
Grant the user permission to upload files to the Nginx web directory.

```bash
sudo chown -R user1:user1 /usr/share/nginx/html
sudo chmod -R 755 /usr/share/nginx/html
```

### 5. Configure vsftpd
Edit the vsftpd configuration file to enable local user access and file uploads.

```bash
sudo nano /etc/vsftpd/vsftpd.conf
```

Ensure the following settings are configured in `/etc/vsftpd/vsftpd.conf`:

```
anonymous_enable=NO
local_enable=YES
write_enable=YES
local_umask=022
chroot_local_user=YES
allow_writeable_chroot=YES
```

Save and exit the file.

### 6. Allow FTP in the Firewall
Add the FTP service to the firewall to allow incoming connections.

```bash
sudo firewall-cmd --permanent --add-service=ftp
sudo firewall-cmd --reload
```

### 7. Restart vsftpd
Apply the configuration changes by restarting the vsftpd service.

```bash
sudo systemctl restart vsftpd
```

### 8. Test the Configuration
Use FileZilla to verify the FTP setup.

- **Host**: `192.168.1.100` (replace with your server's IP address)
- **Username**: `user1` (replace with the username created)
- **Password**: `your_secure_password` (replace with the password set)
- **Port**: `21`

Connect to the server using FileZilla and test uploading a file to `/usr/share/nginx/html`.

## Notes
- Ensure the server's IP address is accessible from the client machine.
- Replace `192.168.1.100`, `user1`, and `your_secure_password` with your actual server IP, username, and password.
- If you encounter connection issues, verify the firewall settings and ensure the vsftpd service is running (`sudo systemctl status vsftpd`).
- For security, consider additional configurations like SSL/TLS for encrypted FTP connections.

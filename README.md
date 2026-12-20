# RHEL and Windows File Exchange via WinSCP

Securely transfer files between Red Hat Enterprise Linux (RHEL) and Windows using **WinSCP** over **SFTP/SCP** (SSH on TCP port `22`).

## Setup on RHEL
- Enable and start SSH: `sudo systemctl enable --now sshd`
- Allow SSH in firewall: `sudo firewall-cmd --permanent --add-service=ssh && sudo firewall-cmd --reload`
- Create shared folder: `sudo mkdir -p /srv/winscp_exchange && sudo chown -R "$USER":"$USER" /srv/winscp_exchange`

## Connect via WinSCP (Windows)
- **Protocol:** `SFTP` | **Host:** `<RHEL-IP>` | **Port:** `22`
- Log in with your RHEL username and password (or SSH key) and drag-and-drop files between panes.

## Verify
- List files on RHEL: `ls -la /srv/winscp_exchange`
- Check integrity: `sha256sum /srv/winscp_exchange/<filename>` (RHEL) and `Get-FileHash <file> -Algorithm SHA256` (Windows PowerShell)

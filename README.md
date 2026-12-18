# ISP Management Solution - Trial Version

A free trial of ISP Management Solution, the web dashboard for MikroTik PPPoE, HotSpot and User Manager.

## Install (Ubuntu 22.04 / 24.04 or Debian 12)

```bash
curl -fsSLO https://raw.githubusercontent.com/YOUR-GITHUB-NAME/YOUR-REPO/main/install-ispmstrial.sh
sudo bash install-ispmstrial.sh
```

The installer asks for the **package password** only. Everything else is set for you:

- The dashboard runs on port **8080**: open `http://<server-ip>:8080`
- It runs as the `ispmstrial` service and starts by itself after a reboot
- It installs `unrar` to open the password-protected package

After the install, create the administrator account, then go to **Settings > Connection Setup** and enter your MikroTik's IP address and API login (API service on port 8728).

## What the trial includes

| Page | Trial limit |
|---|---|
| Dashboard | Works, with a TRIAL watermark on every card |
| PPPoE > Client List | Shows 5 PPPoE accounts only (pay, renew, set expiry, reactivate) |
| PPPoE > Secrets and Profile | Visible, read only |
| HotSpot > User List | Make codes one at a time, 10 codes in all |
| MTIK USERMAN > Users | Make users one at a time, 10 users in all |
| User Management > User Manager | One user account only |
| Traffic Monitoring | The main router's primary ports only |
| Settings > Connection Setup | The main router only |

Every other page is shown in the menu but locked. Codes and users made in the trial count toward the limit even after they are deleted.

**Purchase the full package of ISP Management Solution to use every feature.**

## Service commands

```bash
sudo systemctl status ispmstrial      # is it running?
sudo systemctl restart ispmstrial     # restart it
sudo journalctl -u ispmstrial -n 50   # recent log
```

# DeskStats

Shows your computer's status (CPU, GPU, RAM and temperatures) in an Android widget. This repository has the installer for Linux.

## Phone

Download and install [DeskStats.apk](https://github.com/Ribeiro-MD/DeskStats/releases/latest/download/DeskStats.apk).

## Install on the PC (Linux)

You only need Python 3, which most distros already include.

```
curl -fsSL https://raw.githubusercontent.com/Ribeiro-MD/DeskStats/main/install.sh | sh
```

It starts on its own every time you log in to the PC. The installer shows the IP to use on the phone.

In the app, leave the "IP" field empty and tap **Ligar** (Connect): it finds the PC by itself. You only need to type the IP if there are several PCs on the network.

The PC and the phone must be on the same Wi-Fi network.
If you use a firewall (ufw or firewalld), the installer opens port 8085.

## Uninstall

```
curl -fsSL https://raw.githubusercontent.com/Ribeiro-MD/DeskStats/main/install.sh | sh -s remover
```

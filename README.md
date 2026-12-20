# DeskStats

Shows your computer's status (CPU, GPU, RAM and temperatures) in Android widgets, updated every 2 seconds.

It has two parts: an Android app with the widgets, and a small agent that runs on the PC. This repository has the agent and
its installer for Linux.

## Phone

The APK (version 1.1, Android 8 or newer) is **not available for download at the moment**. The link will be here when it is.

## Install on the PC (Linux)

You only need Python 3, which most distros already include.

```bash
curl -fsSL https://raw.githubusercontent.com/Ribeiro-MD/DeskStats/main/install.sh | sh
```

To read it before running it, or to install from a copy of this repository:

```bash
git clone https://github.com/Ribeiro-MD/DeskStats.git
cd DeskStats
sh install.sh
```

It starts on its own every time you log in to the PC. The installer shows the IP to use on the phone, and its messages are in
Portuguese. If you use a firewall (ufw or firewalld), it opens port 8085 and asks for your password.

## Connect the phone

The PC and the phone must be on the same Wi-Fi network. The app is in Portuguese.

1. Open DeskStats, leave the "IP" field empty and tap **Ligar** (Connect): it finds the PC by itself. You only need to type the
   IP if there are several PCs on the network.
2. Add a DeskStats widget to the home screen.

| Widget | What it shows at first |
|---|---|
| **DeskStats** | CPU, GPU and RAM in rows |
| **DeskStats linha** | Everything in one line |
| **DeskStats mini** | Small, only CPU and GPU |

Each widget has its own settings: rows or columns, which of the three to show, text size, and whether the PC name and time
appear. Temperatures change colour at 60 °C and again at 80 °C.

A notification stays visible while it is connected, because that is what lets Android update the widgets every 2 seconds. With
the screen off it makes no requests, and after the phone restarts it connects again by itself.

## What it can read

| Value | Where it comes from | Works with |
|---|---|---|
| CPU load | `/proc/stat` | Any Linux |
| CPU temperature | `/sys/class/hwmon` | AMD (`k10temp`, `zenpower`) and Intel (`coretemp`) |
| RAM | `/proc/meminfo` | Any Linux |
| GPU load and temperature | `nvidia-smi` | NVIDIA, with the proprietary driver |
| GPU load and temperature | `/sys/class/drm`, `/sys/class/hwmon` | AMD, with `amdgpu` |

Intel GPUs are not supported. Anything that can't be read shows as `--` on the phone.

### Specs used

The agent uses about 24 MB of RAM and 0.1% of one CPU thread, measured over 30 seconds with a request every 2 seconds, on a PC
without an NVIDIA or AMD GPU. With NVIDIA it uses more, because it runs `nvidia-smi` every second.

## Troubleshooting

| Problem | What to do |
|---|---|
| The app doesn't find the PC | Check that both are on the same network, then type the IP by hand. Guest networks often isolate devices. |
| It still doesn't connect | Open `http://PC-IP:8085/` in the phone's browser. If no JSON shows up, it is the firewall or the agent. |
| Is the agent running? | `systemctl --user status deskstats` |
| See the agent's errors | `journalctl --user -u deskstats -e` |
| "Address already in use" | Another program is using port 8085. |
| The PC's IP changed | Nothing: when a request fails, the app looks for the PC again. |

## Security

- The agent **has no password and no encryption**. Anyone on the same network can read what it sends: the PC's name, the GPU
  model, and the CPU, GPU and RAM values.
- It is read-only. It ignores the path and the contents of the request, always gives the same answer, and has no way to run
  commands or change anything on the PC.
- It listens on every network interface (`0.0.0.0`), so only use it on networks you trust, and don't forward port 8085 on your
  router.
- It runs as your user, without root. The installer only uses `sudo` to open the port in the firewall.

## How it works inside

Notes for whoever picks this up later. Code comments are in Portuguese. The source of the Android app is not published here.

### Where things are

| Path | What |
|---|---|
| `agent.py` | The agent, in a single file and with only the Python standard library |
| `install.sh` | Installs, updates and removes the agent |

The agent has three threads: one reads the values every second and keeps the JSON ready, one answers the discovery requests,
and the main one serves HTTP. Requests never wait for the sensors, they get the last values read.

```mermaid
sequenceDiagram
    participant T as Phone
    participant PC as Agent on the PC
    T->>PC: UDP broadcast, port 8085: "DESKSTATS?"
    PC-->>T: "DESKSTATS 8085 <PC name>"
    loop every 2 s, with the screen on
        T->>PC: GET / (port 8085)
        PC-->>T: JSON with the last values
        T->>T: updates the widgets
    end
    Note over T,PC: If a request fails, the phone goes back to the broadcast
```

### What the installer creates

| Path | What |
|---|---|
| `~/.local/share/deskstats/agent.py` | The copy of the agent that runs |
| `~/.config/systemd/user/deskstats.service` | Service that starts it at login and restarts it if it fails |
| `~/.config/autostart/deskstats.desktop` | Used instead of the service on systems without systemd |

**Important:** the PC runs that copy, not the one in the repository. After changing `agent.py`, run `sh install.sh` again. The
same command updates to a newer version.

### Discovery (UDP, port 8085)

The phone sends `DESKSTATS?` to `255.255.255.255` and uses the first answer it gets within 1.5 seconds:
`DESKSTATS <port> <PC name>`.

### HTTP API (port 8085)

Any `GET` returns the same JSON:

```json
{
  "pc": "my-pc",
  "cpuLoad": 4.9,
  "cpuTemp": 52.0,
  "gpuName": null,
  "gpuLoad": null,
  "gpuTemp": null,
  "ramLoad": 62.1,
  "ramUsed": 4.7,
  "ramTotal": 7.5
}
```

| Field | What |
|---|---|
| `pc` | PC name |
| `cpuLoad`, `gpuLoad`, `ramLoad` | Percentage, 0 to 100 |
| `cpuTemp`, `gpuTemp` | Degrees Celsius |
| `gpuName` | GPU model (always `AMD GPU` on AMD) |
| `ramUsed`, `ramTotal` | GiB |

The real values are not rounded. What can't be read is `null`. In the first second after starting, the answer is `{}`.

### Running it by hand

```bash
python3 agent.py 9000          # another port, without installing
curl http://localhost:9000/    # in another terminal
```

Automatic discovery only works on port 8085. With another one, type `IP:port` in the app.

## Uninstall

```bash
curl -fsSL https://raw.githubusercontent.com/Ribeiro-MD/DeskStats/main/install.sh | sh -s remover
```

If the installer opened the port in the firewall, it stays open. To close it: `sudo ufw delete allow 8085`, or with firewalld
`sudo firewall-cmd --permanent --remove-port=8085/tcp --remove-port=8085/udp && sudo firewall-cmd --reload`.

## License

[MIT](LICENSE)

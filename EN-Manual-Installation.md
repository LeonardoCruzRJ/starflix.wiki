Versão em português: [Instalação Manual](Instalação-Manual)

Install StarFlix step by step, without `install.sh`. Use this page on distributions without `apt`, to control each step, or to understand what the [installer](EN-Installation) does.

## Before you begin

- Linux with Python 3.10+, `git`, `pip`, `ffmpeg` and `ffprobe` ([Requirements](EN-Requirements))
- `root` or `sudo` access
- To run as a service: systemd

## 1. Install the system packages

Debian and Ubuntu:

```bash
sudo apt install -y git python3 python3-pip ffmpeg
```

On other distributions, install the equivalents of `git`, `python3`, `pip` and `ffmpeg` with your distribution's package manager.

Check the versions:

```bash
python3 --version
```

```bash
ffmpeg -version
```

## 2. Download the project

```bash
sudo git clone https://github.com/LeonardoCruzRJ/starflix.git /data/starflix
```

```bash
cd /data/starflix
```

> [!NOTE]
> `/data/starflix` is the installer's default folder. You can use another one; just keep the same path in the following steps. All StarFlix paths start from the project folder.

## 3. Install the Python dependencies

```bash
sudo pip3 install --break-system-packages -r requirements.txt
```

StarFlix does not use a virtual environment: the dependencies go into the system Python. The `--break-system-packages` option is required on recent distributions (Debian 12+, Ubuntu 24.04+); if your `pip` does not recognize the option, run the command without it.

## 4. Test

```bash
python3 run.py
```

The server starts on port **32000**. In another terminal:

```bash
curl -s http://127.0.0.1:32000/health
```

```json
{"boot":"3f9c1a7e2b4d","status":"ok"}
```

Stop it with `Ctrl+C`. On the first run StarFlix creates `data/` and its files on its own (the `starflix.db` database and `secret.key`).

## 5. Create the systemd service

The `scripts/starflix.service` file uses `@DIR@` in place of the project folder. Generate the unit with the right path already filled in:

```bash
sed "s|@DIR@|$(pwd)|g" scripts/starflix.service | sudo tee /etc/systemd/system/starflix.service >/dev/null
```

```bash
sudo systemctl daemon-reload
```

```bash
sudo systemctl enable --now starflix
```

The resulting unit (the `Description` text is in Portuguese in the file itself):

```ini
[Unit]
Description=StarFlix - servidor de vídeo (porta padrão 32000)
After=network-online.target remote-fs.target
Wants=network-online.target

[Service]
Type=simple
WorkingDirectory=/data/starflix
EnvironmentFile=-/data/starflix/scripts/.env
ExecStart=/usr/bin/python3 run.py
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

| Line | Effect |
|-|-|
| `EnvironmentFile=-.../scripts/.env` | Loads the variables from [Configuration](EN-Configuration). The `-` makes the file optional |
| `ExecStart=/usr/bin/python3 run.py` | Uses the system Python; if your `python3` is somewhere else, adjust the path |
| `Restart=on-failure` | Restarts 5 s after a failure |

## 6. (Optional) Create the variables file

```bash
touch scripts/.env
```

The file is not versioned (it is in `.gitignore`) and the service works without it. See [Configuration](EN-Configuration) for what to put in it.

## Verification

```bash
systemctl status starflix
```

Open `http://SERVER-IP:32000` in your browser: the administrator creation screen should appear ([Getting Started](EN-Getting-Started)).

## Running without systemd

For a quick test, or on a system without systemd, run directly from the project folder:

```bash
cd /data/starflix && python3 run.py
```

In this mode the process dies when you close the terminal and does not start at boot. Use `tmux`, `screen` or your distribution's service manager to keep it running.

## Docker

The project does **not** include a `Dockerfile`. If you build a container yourself, use `network_mode: host`: without it, mDNS multicast does not leave the container and the apps cannot find the server on their own ([Server and Network](EN-Server-and-Network)).

## Common problems

| Symptom | Cause | What to do |
|-|-|-|
| `error: externally-managed-environment` | `pip` refuses to install into the system Python | Use `--break-system-packages` (step 3) |
| `ModuleNotFoundError: No module named 'flask'` | Dependencies not installed, or installed for another Python | Run step 3 with the same `python3` as in `ExecStart` |
| `Address already in use` | Another process is using port 32000 | `ss -ltnp \| grep 32000`; stop the other process or change the port ([Server and Network](EN-Server-and-Network)) |
| Service in `failed` state | Wrong path in `WorkingDirectory` or `ExecStart` | `journalctl -u starflix -n 50` and check the unit |

## Next steps

[Getting Started](EN-Getting-Started) · [Updating](EN-Updating)

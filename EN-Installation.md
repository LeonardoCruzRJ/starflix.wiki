Versão em português: [Instalação](Instalação)

Install StarFlix on Debian or Ubuntu with **a single command**. The installer downloads the project, installs the dependencies, creates the systemd service and checks that the server answered.

> [!NOTE]
> Another distribution, or want to control every step? Use the [Manual Installation](EN-Manual-Installation).

## Before you begin

- A Debian or Ubuntu server with systemd and `root` access (see [Requirements](EN-Requirements))
- Internet access on the server (apt, GitHub and PyPI)
- To install in `/data/starflix` (default), nothing to prepare: the folder is created

## Install

Run this on the server:

```bash
curl -fsSL https://raw.githubusercontent.com/LeonardoCruzRJ/starflix/main/install.sh | sudo bash
```

When it finishes, the installer shows something like this (the installer prints its messages in Portuguese, so they are quoted exactly):

```text
✔ StarFlix 1.0.697 instalado e rodando.
  Acesse:  http://192.168.0.10:32000
  Logs:    journalctl -u starflix -f
  Atualizar: execute este instalador novamente.
```

Open the address shown in your browser and follow [Getting Started](EN-Getting-Started).

> [!TIP]
> Prefer to read the script before running it? Download it, read it and only then run it:
> ```bash
> curl -fsSL -o install.sh https://raw.githubusercontent.com/LeonardoCruzRJ/starflix/main/install.sh
> ```
> ```bash
> less install.sh
> ```
> ```bash
> sudo bash install.sh
> ```

## Options

Set the variables **after `sudo`** so they reach the script:

| Variable | Default | Description |
|-|-|-|
| `STARFLIX_DIR` | `/data/starflix` | Installation folder |
| `STARFLIX_BRANCH` | `main` | Branch to install |
| `STARFLIX_REPO` | `https://github.com/LeonardoCruzRJ/starflix.git` | Repository (use it to install from a *fork*) |

Example, installing in `/opt/starflix`:

```bash
curl -fsSL https://raw.githubusercontent.com/LeonardoCruzRJ/starflix/main/install.sh | sudo STARFLIX_DIR=/opt/starflix bash
```

> [!IMPORTANT]
> Write `sudo STARFLIX_DIR=... bash`. With `STARFLIX_DIR=... curl ... | sudo bash` the variable applies only to `curl` and the installer ignores it.

## What the installer does

| # | Step | Detail |
|-|-|-|
| 1 | Checks the environment | Needs `root`, `apt-get` and `systemctl`; otherwise it stops with an error message |
| 2 | Installs packages | `git`, `python3`, `python3-pip`, `ffmpeg`, `curl`, `ca-certificates` |
| 3 | Downloads the project | `git clone` into `STARFLIX_DIR`, **without** the `imagens/` folder (used only by the README on GitHub). If the folder is already a StarFlix repository, it only updates it ([Updating](EN-Updating)) |
| 4 | Installs Python dependencies | `pip3 install -r requirements.txt`. It tries `--break-system-packages` first (required on Debian 12+ and Ubuntu 24.04+) and, if pip does not accept the option, repeats without it |
| 5 | Prepares folders | Creates `data/posters`, `data/transcode`, `data/subs`, `data/avatars`, `data/backups` and an empty `scripts/.env`, if it does not exist |
| 6 | Creates the service | Writes `/etc/systemd/system/starflix.service` with the installation path, enables it at boot and (re)starts it |
| 7 | Verifies | Waits up to 30 s for `GET /health` to answer, on the port saved in the database (or 32000) |
| 8 | Summarizes | Shows the version, the access address and useful commands |

### Where things live

| What | Where |
|-|-|
| Code | `/data/starflix` (or `STARFLIX_DIR`) |
| Database, covers, subtitles, backups | `/data/starflix/data/` |
| Environment variables | `/data/starflix/scripts/.env` |
| Service | `/etc/systemd/system/starflix.service` |

> [!NOTE]
> The systemd unit does not set `User=`, so StarFlix runs as **root**. This guarantees it can read any media folder, including network mounts. See [Security](EN-Security).

The unit uses `After=network-online.target remote-fs.target`: StarFlix only starts after the network and the remote file systems (NFS, SMB) are mounted, which avoids "empty" libraries at boot.

## Verification

```bash
systemctl status starflix
```

The expected state is `active (running)`. To check the HTTP response:

```bash
curl -s http://127.0.0.1:32000/health
```

```json
{"boot":"3f9c1a7e2b4d","status":"ok"}
```

The `boot` value changes every time the process starts. If you changed the port in **Settings → Server**, use the new port. The installed version appears at:

```bash
curl -s http://127.0.0.1:32000/api/server-info
```

## Useful commands

| To... | Command |
|-|-|
| See the status | `systemctl status starflix` |
| Follow the logs | `journalctl -u starflix -f` |
| Restart | `sudo systemctl restart starflix` |
| Stop | `sudo systemctl stop starflix` |
| Smoke test | `python3 /data/starflix/scripts/smoke_test.py` |

The smoke test uses temporary data and does **not** touch `data/`.

## Opening the port in the firewall

If the server uses `ufw`:

```bash
sudo ufw allow 32000/tcp
```

For automatic discovery (mDNS) to work between devices, the network must allow multicast; see [Server and Network](EN-Server-and-Network).

## Common problems

The error messages are quoted exactly as the installer prints them (in Portuguese).

| Message or symptom | Cause | What to do |
|-|-|-|
| `Erro: execute como root (sudo).` | You ran it without `sudo` | Run it with `sudo` |
| `Erro: este instalador suporta Debian/Ubuntu (apt).` | A distribution without `apt` | [Manual Installation](EN-Manual-Installation) |
| `Erro: systemd não encontrado.` | No systemd (e.g., a simple container) | [Manual Installation](EN-Manual-Installation) |
| `Erro: <pasta> já existe e não é um repositório do StarFlix.` | The target folder has other files | Choose another one with `STARFLIX_DIR` or empty the folder |
| `Erro: o serviço não respondeu.` | The service did not start within 30 s | `journalctl -u starflix -n 50` and see [Troubleshooting](EN-Troubleshooting) |
| The page does not open from another computer | Firewall or a different port | Open the port; check `ss -ltnp \| grep 32000` |

## Next steps

[Getting Started](EN-Getting-Started) · [Configuration](EN-Configuration) · [Android Apps](EN-Android-Apps)

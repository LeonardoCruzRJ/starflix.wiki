Versão em português: [Segurança](Segurança)

This page shows what StarFlix protects by itself, what it does **not** protect and what to do before opening the server to the outside of your network. StarFlix is designed around a trusted home network; when you expose it to the internet, part of the protection becomes yours.

## Before you begin

- `sudo` access to the server and to the reverse proxy, if you have one ([Server and Network](EN-Server-and-Network))
- Know your case: **local network only**, **VPN** or **open internet**

## What StarFlix does

| Area | How it works |
|-|-|
| **Passwords** | Stored only as a **salted hash** (Werkzeug); never in plain text |
| **Session** | `starflix_session` cookie, `HttpOnly`, `SameSite=Lax`, valid for **30 days**, signed with the key from `STARFLIX_SECRET` or from `data/secret.key` (permission `600`) |
| **Login** | **5 wrong attempts in a row** block the IP address for **5 minutes** (also when changing the password) |
| **Devices (TV and phone)** | Own token per device; the database keeps **only the hash** ([Pairing and Devices](EN-Pairing-and-Devices)) |
| **Pairing codes** | TV code of **6 characters**, valid for **10 minutes**; phone QR valid for **60 seconds**; phone link **24 hours**; all **single use** |
| **Pairing attempts** | At most **10 wrong codes per 10 minutes**, per IP |
| **Library access** | Every cover, video and page checks whether the account has access to the library ([Users, Profiles and Access](EN-Users-Profiles-and-Access)) |
| **Administration** | Administrator screens answer **403** to anyone who is not an administrator |
| **Backups** | Written with permission `600` ([Backup and Restore](EN-Backup-and-Restore)) |
| **Your videos** | StarFlix has no function that **deletes** video files; it only touches its own data (`data/`), downloaded subtitles and optimized versions |

## What StarFlix does **not** do

| Point | Consequence |
|-|-|
| **No built-in HTTPS** | Traffic, including the password, travels in plain text. For access from outside, put an HTTPS proxy in front ([Server and Network](EN-Server-and-Network#reverse-proxy-and-https)) |
| **The cookie does not have the `Secure` attribute** | If the site also answers over HTTP, the browser may send the cookie unencrypted. Close the proxy HTTP port or redirect to HTTPS |
| **Minimum password of 4 characters** | No complexity rule. Use long passwords, especially on administrator accounts |
| **The login block is per IP and lives only in memory** | Behind a proxy, **everyone** arrives with the proxy IP: 5 wrong attempts from anyone block **everybody** for 5 minutes. Restarting the service resets the count |
| **No CSRF token** | Protection against forged requests is the cookie `SameSite=Lax` |
| **No notice of a new version** | The app does not warn about security updates: keep track yourself ([Updating](EN-Updating)) |
| **No two-factor authentication** | Only username and password |

## Who sees what, without logging in

Few routes answer without an account:

| Route | What it shows |
|-|-|
| `/login` and `/setup` | Sign-in screen; **`/setup` only works while no user exists** |
| `/health` | `status: ok` and an identifier of the server boot |
| `/api/server-info` | Server **name**, **version**, **port**, external address and local addresses, and whether mDNS is on. It accepts requests from any site (open CORS) and limits to **60 requests per minute per IP** |
| Pairing screens (`/tv`, `/phone`, codes) | Only what is needed to pair, with the limits above |

> [!WARNING]
> Anyone who reaches the port sees the server **version** at `/api/server-info`. Keep StarFlix up to date and avoid leaving the direct port open to the internet.

## When installing: create the administrator right away

On a new server, the **first access to `/setup` becomes the administrator**. If the port is already exposed before that, someone else can get there first.

1. Install with the port **closed to the outside** (local network only)
2. Open `/setup` and create the administrator with a strong password
3. Only then publish the server, if that is your case

## Before exposing it to the internet

The order from safest to least safe:

| Option | When to use | Note |
|-|-|-|
| **VPN** (WireGuard, Tailscale or similar) | Only you and the family | The StarFlix port is never public |
| **Tunnel** (Cloudflare Tunnel and similar) | Without opening ports on the router | The tunnel does the HTTPS; the IP StarFlix sees is the tunnel one |
| **Reverse proxy with HTTPS** | Your own domain | See the list below |

With a reverse proxy:

1. **HTTPS** with a valid certificate; redirect HTTP to HTTPS
2. **Firewall**: block the StarFlix port to the outside and keep the proxy on the same server pointing to `127.0.0.1` ([Server and Network](EN-Server-and-Network#reverse-proxy-and-https))
3. **Attempt limit on the proxy itself**, since the StarFlix block applies to everyone together. In nginx:

```nginx
limit_req_zone $binary_remote_addr zone=starflix_login:10m rate=5r/m;

location = /login {
    limit_req zone=starflix_login burst=5 nodelay;
    proxy_pass http://127.0.0.1:32000;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host $host;
}
```

4. Enter the external address in **Settings → Server** so the apps QR points to the right address
5. Use long, unique passwords, especially on administrator accounts

> [!NOTE]
> StarFlix uses `X-Forwarded-Proto` and `X-Forwarded-Host` to build the pairing address. It does **not** read `X-Forwarded-For`: the IP for the login block is always the proxy one.

## Accounts, sessions and devices

| Situation | What to do |
|-|-|
| Change your **own** password | Check **Sign out of connected devices after changing the password** to end the other sessions |
| Change **someone else's** password (Settings → Users) | It does **not** end their sessions. To drop them, the person changes the password checking the option above, or the administrator deletes the account |
| Suspected stolen cookie | Change the password with the option to sign out of the other devices |
| Everyone needs to sign out | Change `STARFLIX_SECRET` (or delete `data/secret.key`) and restart: all sessions drop ([Configuration](EN-Configuration)) |
| Lost TV or phone | At `/tv` or `/phone`, click **Revoke** next to the device |
| Someone should no longer get in | Delete the account: their sessions and devices stop being valid |

> [!IMPORTANT]
> Changing the password does **not** disconnect paired TVs and phones. The device token stops being valid only when it is **revoked** or when the user is deleted ([Pairing and Devices](EN-Pairing-and-Devices)).

## What an administrator can do

A StarFlix administrator can:

- List the **folders of the entire server** when choosing a library folder (the list shows only folder names, not files)
- Change API keys, port, address and server settings
- Restore a backup and restart the server
- Create, change and delete accounts

Grant **Administrator** only to those who need it ([Users, Profiles and Access](EN-Users-Profiles-and-Access)).

## Keys, backups and sensitive files

| Item | Where | Care |
|-|-|-|
| API keys (TMDB, TheTVDB, OMDb, SubDL) | In the `starflix.db` database and therefore in **every backup** | Keep the copies out of reach of third parties |
| Session secret | `data/secret.key` (`600`) or `STARFLIX_SECRET` | Whoever has it can forge sessions. Never publish it |
| `scripts/.env` | Installation folder | It may contain `STARFLIX_SECRET`: `sudo chmod 600 scripts/.env` |
| Downloaded backups | Your machine | They contain users, password hashes and API keys |
| Repository or screenshots | Wherever you publish | Do not show the `.env`, the external address or the pairing QR codes |

## The service runs as root

The `starflix.service` unit from the installer **does not set `User=`**: the server, and `ffmpeg` with it, runs as **root**. That makes it easy to reach any video folder, but it increases the damage of a flaw. If you want to reduce the risk, run it as its own user:

1. Create the user and give it the installation folder and the data:

```bash
sudo useradd --system --home /data/starflix --shell /usr/sbin/nologin starflix
```

```bash
sudo chown -R starflix:starflix /data/starflix
```

2. Make sure that user can **read** the video folders and **write** to them, if you want to download subtitles from SubDL (the `.srt` is written next to the video)
3. Set the user in the unit, without touching the original file:

```bash
sudo systemctl edit starflix
```

```ini
[Service]
User=starflix
Group=starflix
```

4. Restart and check the log:

```bash
sudo systemctl restart starflix
```

```bash
sudo journalctl -u starflix -n 50
```

> [!WARNING]
> After changing the user, test a library scan, a playback and a backup. Permission failures show in the log as file access errors.

## Verification

- [ ] The administrator account has a strong password and `/setup` redirects to `/`
- [ ] The StarFlix port does not answer from the internet (only the proxy or the VPN)
- [ ] The external address opens over **HTTPS** and HTTP redirects
- [ ] `/login` on the proxy limits attempts (excess attempts get 503)
- [ ] `ls -l /data/starflix/data/secret.key` shows `-rw-------`
- [ ] Revoking a test TV at `/tv` sends it back to the code screen

## Common problems

| Symptom | Cause | Fix |
|-|-|-|
| **Too many attempts. Wait a few minutes.** for everyone | Per-IP block behind a proxy (everyone uses the proxy IP) | Wait 5 minutes or restart the service; put an attempt limit on the proxy |
| **Too many wrong attempts** on pairing | More than 10 wrong codes in 10 minutes from the same IP | Wait 10 minutes and check the code on the TV screen |
| The person is still signed in after I changed their password | Changing it on the **Users** screen does not end sessions | They change the password with the option to sign out of the other devices |
| The app accepts connecting over `http://` | The Android app allows HTTP, so it works on a local network | Use HTTPS on the external address and leave HTTP only for the LAN |
| Someone else created the administrator | `/setup` was exposed before the first access | Stop the service, restore a backup from before the improper access and create the administrator with the port closed ([Backup and Restore](EN-Backup-and-Restore)) |
| Permission errors after changing `User=` | The new user cannot read the videos or cannot write to `data/` | Adjust owner and permissions; see `journalctl` |

## Next steps

[Server and Network](EN-Server-and-Network) · [Users, Profiles and Access](EN-Users-Profiles-and-Access) · [Pairing and Devices](EN-Pairing-and-Devices) · [Configuration](EN-Configuration) · [Backup and Restore](EN-Backup-and-Restore) · [Updating](EN-Updating) · [Monitoring and Logs](EN-Monitoring-and-Logs)

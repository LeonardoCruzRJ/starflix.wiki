Versão em português: [Servidor e Rede](Servidor-e-Rede)

Define how browsers and Android apps find StarFlix: port, name, external address, automatic discovery (mDNS), reverse proxy with HTTPS and firewall. All of this is done in **Settings → Server**, except the proxy and firewall, which live outside StarFlix.

## Before you begin

- Sign in as an **administrator** (the **Server** screen only opens for administrators)
- Know whether access will be only inside your home or also over the internet

## How StarFlix listens on the network

| Item | Value |
|-|-|
| Protocol | Plain **HTTP** (there is no built-in HTTPS; see [Reverse proxy and HTTPS](#reverse-proxy-and-https)) |
| Interfaces | All (`0.0.0.0`), IPv4 |
| Port | `32000` by default, changeable on the **Server** screen |
| Discovery | mDNS announcement `_starflix._tcp.local.` (optional, on by default) |

The site, the API, video streaming and the apps all use the **same port**.

## Settings → Server

| Field | What it does |
|-|-|
| **Server name** | Appears in the apps and in the mDNS announcement. Up to 60 characters; empty goes back to `StarFlix` |
| **External address** | Address through which apps **away from home** reach the server. It also goes into the pairing QR codes and links |
| **Port** | Server port (1024 to 65535) |
| **Announce the server on the local network (mDNS)** | Lets the apps find the server on their own on the local network |
| **Local network addresses** | List detected by the server (`http://IP:PORT`), for reference only |
| **Server identifier** | Fixed code generated on first read; the apps use it to recognize this server at any address |

### External address

Type the domain or IP; StarFlix normalizes the text when you save. Rules:

- Accepts `http` or `https`, a domain or an IP, and an optional `:port`. **No path** (nothing after the address), no username and no password
- Without a scheme, StarFlix chooses: `http` for an IP, `localhost`, `.local`, `.lan` or when there is a port; `https` for a domain without a port
- The trailing slash and the default port (80 for `http`, 443 for `https`) are removed

| Typed | Saved |
|-|-|
| `filmes.exemplo.com` | `https://filmes.exemplo.com` |
| `200.10.20.30:32000` | `http://200.10.20.30:32000` |
| `https://filmes.exemplo.com:443/` | `https://filmes.exemplo.com` |

The **Test** button queries `/api/server-info` at the given address and tells you whether it reached **this** server, **another** StarFlix, something that is not StarFlix, or nothing. The test starts from **your browser**: if the StarFlix page is on `https`, the browser does not test an `http` address.

> [!IMPORTANT]
> Without an external address, apps away from home cannot find the server. With a local network address (for example `192.168.0.10`), the screen warns that apps away from home will not reach it. Use a domain or a public IP.

When the external address is blank, QR codes and phone links use the address the browser used to open the screen.

### Port

1. In **Settings → Server**, enter the new port and save.
2. StarFlix checks that the port is free. If it is in use, the screen refuses and says so.
3. Once the port is accepted, the server **restarts by itself** in about 2 seconds, without going through systemd, and opens on the new port.

> [!WARNING]
> After changing the port, update the **firewall**, the **router port forward**, the reverse proxy and the external address. The browser tab also has to be opened again at the new address.

The port is saved in the database, **not** in an environment variable (see [Configuration](EN-Configuration)).

### Automatic discovery (mDNS)

With the switch on, StarFlix announces `_starflix._tcp.local.` on the local network, with identifier, name and version. The Android apps use this announcement to find the server without typing anything.

| Detail | Behavior |
|-|-|
| Announced addresses | The machine's IPv4, excluding `127.x`, link-local and `docker*`, `br-*`, `veth*`, `virbr*` interfaces |
| Re-evaluation | Every 5 minutes (new IP from DHCP, switch changed) and immediately when you save the screen |
| Dependency | Python library `zeroconf` (already in `requirements.txt`) |
| Failures | Silent: the server starts normally, and the reason goes to the log |

mDNS uses multicast (UDP 5353) and does **not cross** routers or different networks. If it does not work, the apps can still connect through the external address, by QR code, by link or by typing the address ([Android Apps](EN-Android-Apps)).

## Reverse proxy and HTTPS

StarFlix does not generate certificates and does not speak HTTPS. For HTTPS and a domain, put a reverse proxy (Caddy, nginx, etc.) in front and point it to StarFlix's port.

Caddy, with an automatic certificate:

```text
filmes.exemplo.com {
    reverse_proxy 127.0.0.1:32000
}
```

nginx (example; the certificate part is up to you):

```text
location / {
    proxy_pass http://127.0.0.1:32000;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host $host;
    proxy_buffering off;
    proxy_read_timeout 300s;
}
```

The proxy must forward `Host`, `X-Forwarded-Proto` and `X-Forwarded-Host`: TV pairing uses these headers to build the public address. Then, in **Settings → Server**, enter the external address (`https://filmes.exemplo.com`).

> [!IMPORTANT]
> **Behind a proxy, every request arrives with the proxy's IP.** StarFlix does not read `X-Forwarded-For`, and the per-IP limits apply to **everyone together**: the login lock (5 wrong attempts in a row lock for 5 minutes) and the limits on TV code requests and on `/api/server-info` (60 per minute). One person mistyping the password can lock everyone's login for 5 minutes. See [Security](EN-Security).

> [!TIP]
> StarFlix listens on all interfaces even with a proxy. To make sure only the proxy reaches it, block the port from outside in the firewall and keep the proxy on the same server, pointing to `127.0.0.1`.

## Firewall

With `ufw`, open StarFlix's port (or only the proxy's, if you use a proxy):

```bash
sudo ufw allow 32000/tcp
```

For mDNS to work, the network must allow multicast and the server must accept incoming UDP 5353:

```bash
sudo ufw allow 5353/udp
```

For internet access, forward the public port to the server's port on the router (or to 443, in the case of the proxy).

## Verification

Port listening:

```bash
ss -ltnp | grep 32000
```

What the server tells the apps (external address, local addresses, version):

```bash
curl -s http://127.0.0.1:32000/api/server-info
```

```json
{"app":"starflix","id":"…","mdns":true,"name":"StarFlix","port":32000,"urls":{"external":"https://filmes.exemplo.com","local":["http://192.168.0.10:32000"]},"version":"1.0.697"}
```

mDNS announcement, from another computer on the network (requires the `avahi-utils` package):

```bash
avahi-browse -rt _starflix._tcp
```

The log records the announcement or the reason for failure:

```bash
journalctl -u starflix | grep mDNS
```

## Common problems

| Symptom | Cause | What to do |
|-|-|-|
| The page does not open from another computer | Firewall or a different port | Open the port and check `ss -ltnp \| grep 32000` |
| When saving the port: "Port {port} is already in use by another program." | Another program is using the port | Choose another one or stop the other program |
| After changing the port, the site does not open | The browser still points to the old port | Open `http://IP:NEW-PORT` |
| The app does not find the server on its own | mDNS off, no multicast, another subnet or `zeroconf` missing | Turn the switch on, check `journalctl -u starflix \| grep mDNS` and use an address, QR or link |
| Apps away from home do not connect | No external address, or a local network address | Enter a domain or public IP in **Server** and open the port on the router |
| **Test** says "Could not reach the server at this address (from this browser)." | Wrong address, closed port or DNS not pointing | Test with `curl -s ADDRESS/api/server-info` from outside the network |
| **Test** says it does not test `http` from `https` | Browser block | Open StarFlix over `http` to test, or test with `curl` |
| TV or phone pairs with the wrong address behind a proxy | The proxy does not forward `Host`/`X-Forwarded-*` | Fix the headers on the proxy |
| Login locked for everyone behind a proxy | Per-IP limit seeing only the proxy's IP | Wait 5 minutes; see [Security](EN-Security) |
| Warning "This is a local network address" | Private external address (`192.168.x.x`, `.local`, `.lan`) | Use the internet-facing address |

## Next steps

[Libraries](EN-Libraries) · [Android Apps](EN-Android-Apps) · [Security](EN-Security)

Versão em português: [Usuários, Perfis e Acesso](Usuários-Perfis-e-Acesso)

Who signs in to StarFlix, how each person organizes what they watch, and which libraries each account can see. StarFlix separates three things: the **account** (login and password), the **profiles** (who is watching) and the **access** (which libraries the account sees).

## Before you begin

- Sign in as an **administrator** to create accounts, remove accounts and grant access to libraries
- Have at least one [library](EN-Libraries) created, so there is something to grant
- Each person in the household should have **their own account**; profiles are for separating who uses the same account (a family, for example)

## Account, profile and access

| Concept | What it is | Who manages it |
|-|-|-|
| **Account** | Username and password to sign in; it is or is not an administrator | Administrator (**Settings → Users**) |
| **Profile** | A "person" inside the account, chosen on **Who's watching?** | Account owner |
| **Access** | The set of libraries the account sees | Administrator (**Settings → Library access**) |

Access applies to the **whole account**: all profiles in the account see the same libraries.

## Accounts

### First account

The first account is created on the `/setup` screen and is always an **administrator** ([Getting Started](EN-Getting-Started)). The screen only works while no user exists.

### Add a user

1. Open **Settings → Users** and click **Add user**.
2. Enter the **username** and the **password** (at least 4 characters).
3. Check **Administrator** only if the person will manage the server.
4. Save.

The username is not case-sensitive, both when signing in and when checking for duplicates: `Ana` and `ana` are the same account, and StarFlix rejects the second one with "Username already exists.".

> [!IMPORTANT]
> A new user **sees no library** until you grant access (see [Library access](#library-access)). Administrators see all of them.

### Edit and remove

In the list, each row shows the username, whether it is an **Administrator** or the number of libraries it has access to, and the action buttons.

| Action | What happens |
|-|-|
| **Edit → New password** | Changes the account password. Left blank, it keeps the current one (at least 4 characters) |
| **Edit → Administrator** | Promotes or demotes the account. Takes effect immediately, on the person's next request. You **cannot change your own** administrator flag |
| **Library access** (padlock) | Opens the access screen already on that account. Disabled for administrators |
| **Remove** | Deletes the account, **all of its profiles** (progress, My List, ratings and preferences) and the pictures. It cannot be undone. You cannot remove your **own** account |

> [!NOTE]
> Changing another person's password on the **Users** screen **does not end** the sessions they already have open. To drop them, the person changes their own password with the option to sign out of other devices (see [Password](#password-and-sessions)).

### Connected TVs

The same screen lists the **Connected TVs** of all users, with the **Revoke** button. A revoked TV goes back to the pairing screen ([Pairing and Devices](EN-Pairing-and-Devices)).

## Library access

In **Settings → Library access**:

1. Choose the account in the list (administrators do not appear: they already access everything).
2. Check the libraries it can see. The option with the server name (**All Libraries**) checks all of them at once.
3. Save.

Each save **replaces** that account's previous set. Shortcuts that lead to the same list:

- The padlock button on the user's row, in **Users**
- **Grant Access…** in the library menu, to choose who sees a specific library
- **Grant Access** on the page of a movie, series or video, which grants **the item's library** to another user (type the username)

### What access controls

- Libraries, items, search and Home only show what the account can see; direct addresses of libraries that were not granted are also refused
- Deleting a library removes access to it from all accounts
- The **Visibility** option of each library ([Libraries](EN-Libraries)) is another filter, applied on top of access

## Profiles

After signing in, StarFlix shows **Who's watching?**. Choosing a profile opens Home with that profile's data. While no profile is chosen, the site sends you back to this screen.

### Create, edit and delete

1. On **Who's watching?**, click **Add Profile**.
2. Type the **name** (up to 30 characters; repeated spaces become one) and, if you want, add a **picture** (JPG, PNG or WebP, up to 10 MB).
3. To edit or delete, click **Manage Profiles**: the pencil edits and the trash can deletes; **Done** leaves manage mode.

Deletion rules:

- Profiles can only be deleted **in the web version**; the phone and TV apps do not delete profiles
- The **key profile** (the first profile created in the account) is **never** deleted
- The profile in use can only delete **itself**; the key profile can delete any profile in the account
- Deleting a profile erases its data (progress, My List, ratings, preferences) and its picture

### What belongs to each profile

| Per profile | Shared by the account |
|-|-|
| Progress and "watched" | Username (login) and password |
| My List and ratings (stars) | Full name, location, bio and link |
| Home rows and library view | Join date badge |
| **Personal Settings** preferences (language, audio and subtitles, subtitle style, skip intro, watched indicators, ratings) | Libraries granted |

A profile that has not saved its own preferences yet starts from the account's.

### Account information

In **Personal Settings** (user menu), the account owner changes:

| Field | Rule |
|-|-|
| **Username** | 1 to 40 characters, no spaces, unique (not case-sensitive) |
| **Full name**, **Location** | Up to 60 characters each |
| **Bio** | Up to 500 characters |
| **Link** | Up to 200 characters; must start with `http://` or `https://` (without the prefix, StarFlix adds `https://`) |
| **Badges** | Shows or hides "Joined <year>" |

## Password and sessions

### Change your own password

1. Open **Personal Settings → Security → Password**.
2. Enter the **current password**, the **new password** (at least 4 characters) and the confirmation.
3. Check **Sign out of connected devices after changing the password** to end the other open sessions of this account.

### How sign-in works

| Item | Value |
|-|-|
| Session | `starflix_session` cookie, valid for **30 days**, `HttpOnly` and `SameSite=Lax` |
| Lockout | **5 wrong passwords in a row** lock the IP address for **5 minutes**. It also applies to a wrong current password when changing the password |
| Lockout memory | Kept in memory only: restarting the service resets the count |
| Session key | `STARFLIX_SECRET` or the `data/secret.key` file; changing the key ends **all** sessions ([Configuration](EN-Configuration)) |
| TVs and phones | Use the device's own token; they stay connected after a password change until revoked ([Pairing and Devices](EN-Pairing-and-Devices)) |

> [!WARNING]
> Behind a reverse proxy, all requests arrive with the proxy's IP and the lockout applies to **everyone together** ([Server and Network](EN-Server-and-Network)).

### Forgot the password

Another administrator resets the password in **Settings → Users → Edit**. If you are the **only** administrator, there is no official command; you have to write a new password directly to the database, with the service stopped (adjust the database path, the user and the password):

```bash
sudo systemctl stop starflix
```

```bash
sudo python3 -c "import sqlite3; from werkzeug.security import generate_password_hash as g; c=sqlite3.connect('/data/starflix/data/starflix.db'); c.execute('UPDATE users SET password_hash=?, session_ver=session_ver+1 WHERE username=?', (g('NOVA_SENHA'), 'admin')); c.commit()"
```

Replace `NOVA_SENHA` with the password you want and `admin` with the username. Then start the service:

```bash
sudo systemctl start starflix
```

> [!CAUTION]
> The command leaves the password in the terminal history. Sign in to StarFlix and change the password in **Personal Settings** right afterward, and clear the history (`history -c`).

## Verification

- [ ] The new account signs in at `/login` and lands on **Who's watching?**
- [ ] After choosing a profile, Home shows **only** the libraries granted
- [ ] In **Users**, the account's row shows "Access to N libraries"
- [ ] A profile created by the account also appears on that account's TV and phone

## Common problems

| Symptom | Cause | Fix |
|-|-|-|
| New user sees an empty Home | No library granted | Grant it in **Library access** |
| "Username already exists." | Repeated name, ignoring case | Choose another name |
| "Too many attempts. Wait a few minutes." | 5 wrong passwords in a row from the same IP | Wait 5 minutes or restart the service |
| "You cannot remove your own account." | Tried to remove the account you are signed in with | Sign in with another administrator account |
| Trash can does not appear on the profile | Key profile, a profile the profile in use cannot delete, or access through the app | Sign in through the browser, with the key profile |
| Session dropped on its own in a browser | The password was changed with "Sign out of connected devices" checked, or the account was removed | Sign in again with the current password |
| Everyone was signed out after editing `.env` | `STARFLIX_SECRET` changed | Sign in again; avoid changing the key |
| Administrator cannot change their own admin flag | Protection against being left with no administrators | Ask another administrator |

## Next steps

[Libraries](EN-Libraries) · [Languages](EN-Languages) · [Pairing and Devices](EN-Pairing-and-Devices) · [Security](EN-Security)

# 🛡️ EndeavourOS System Config Backup

> A lightweight, automated weekly backup solution for your XFCE system configs, theming, shell settings, and installed packages — no bloat, no full disk images.

![OS](https://img.shields.io/badge/OS-EndeavourOS-purple?style=flat-square&logo=arch-linux)
![DE](https://img.shields.io/badge/DE-XFCE4-blue?style=flat-square)
![Shell](https://img.shields.io/badge/Shell-Fish-green?style=flat-square)
![Automation](https://img.shields.io/badge/Automation-systemd%20timer-orange?style=flat-square)

---

## 📦 What Gets Backed Up

| Category | Path | What it saves |
|----------|------|---------------|
| System configs | `/etc/` | Network, display, services, hostname |
| XFCE settings | `~/.config/xfce4/` | Panel layout, keybindings, workspaces |
| Window manager | `~/.config/xfwm4/` | Xfwm4 settings |
| GTK theming | `~/.config/gtk-3.0/`, `~/.config/gtk-4.0/`, `~/.gtkrc-2.0` | App appearance |
| Themes & Icons | `~/.themes/`, `~/.icons/` | Visual theming |
| Fish shell | `~/.config/fish/` | Aliases, prompt, functions, abbreviations |
| Package list | `pkglist-native.txt`, `pkglist-aur.txt` | All installed packages |

> ✅ XFCE panel is saved **pixel-perfect** — position, size, every applet and its settings are fully restored.

---

## 🚀 Setup

### Step 1 — Create the backup script

```bash
sudo nano /usr/local/bin/sysconfig-backup.sh
```

Paste the following:

```bash
#!/bin/bash

BACKUP_DIR="/home/goplunaplu/sysconfig-backups/$(date +%Y-%m-%d)"
USER_HOME="/home/goplunaplu"

mkdir -p "$BACKUP_DIR/etc"
mkdir -p "$BACKUP_DIR/config/xfce4"
mkdir -p "$BACKUP_DIR/config/gtk-3.0"
mkdir -p "$BACKUP_DIR/config/gtk-4.0"
mkdir -p "$BACKUP_DIR/config/fish"
mkdir -p "$BACKUP_DIR/themes"
mkdir -p "$BACKUP_DIR/icons"

echo "Backing up /etc..."
sudo rsync -aAXH /etc/ "$BACKUP_DIR/etc/"

echo "Backing up XFCE & theming configs..."
rsync -aAXH "$USER_HOME/.config/xfce4/" "$BACKUP_DIR/config/xfce4/"
rsync -aAXH "$USER_HOME/.config/gtk-3.0/" "$BACKUP_DIR/config/gtk-3.0/"
rsync -aAXH "$USER_HOME/.config/gtk-4.0/" "$BACKUP_DIR/config/gtk-4.0/"
[ -d "$USER_HOME/.themes" ] && rsync -aAXH "$USER_HOME/.themes/" "$BACKUP_DIR/themes/"
[ -d "$USER_HOME/.icons" ] && rsync -aAXH "$USER_HOME/.icons/" "$BACKUP_DIR/icons/"
[ -f "$USER_HOME/.gtkrc-2.0" ] && cp "$USER_HOME/.gtkrc-2.0" "$BACKUP_DIR/"

echo "Backing up fish shell configs..."
rsync -aAXH "$USER_HOME/.config/fish/" "$BACKUP_DIR/config/fish/"

echo "Saving package lists..."
pacman -Qqe > "$BACKUP_DIR/pkglist-native.txt"
pacman -Qqm > "$BACKUP_DIR/pkglist-aur.txt"

echo "Done! Backup saved to: $BACKUP_DIR"
```

Make it executable:

```bash
sudo chmod +x /usr/local/bin/sysconfig-backup.sh
```

---

### Step 2 — Create systemd service

```bash
sudo nano /etc/systemd/system/sysconfig-backup.service
```

```ini
[Unit]
Description=Weekly system config backup

[Service]
Type=oneshot
ExecStart=/usr/local/bin/sysconfig-backup.sh
User=goplunaplu
```

---

### Step 3 — Create systemd timer (weekly)

```bash
sudo nano /etc/systemd/system/sysconfig-backup.timer
```

```ini
[Unit]
Description=Run sysconfig backup weekly

[Timer]
OnCalendar=weekly
Persistent=true

[Install]
WantedBy=timers.target
```

Enable and start:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now sysconfig-backup.timer
```

---

### Step 4 — Test it manually

```bash
sudo /usr/local/bin/sysconfig-backup.sh
ls ~/sysconfig-backups/
```

You should see a dated folder like `2026-03-13/` with all your configs inside.

---

## 🗂️ Backup Folder Structure

```
sysconfig-backups/
└── 2026-03-13/
    ├── etc/                  ← full /etc
    ├── config/
    │   ├── xfce4/            ← panel, keybindings, settings
    │   ├── gtk-3.0/
    │   ├── gtk-4.0/
    │   └── fish/             ← shell aliases, prompt, functions
    ├── themes/
    ├── icons/
    ├── .gtkrc-2.0
    ├── pkglist-native.txt    ← pacman packages
    └── pkglist-aur.txt       ← AUR packages
```

Each weekly run creates a **new dated folder** — old backups are kept until you delete them manually.

---

## 🔄 Restore (Same PC)

After a fresh install, restore in this exact order:

```bash
# 1. Reinstall all packages first (before configs!)
sudo pacman -S --needed - < ~/sysconfig-backups/YYYY-MM-DD/pkglist-native.txt

# 2. Restore system and user configs
sudo rsync -aAXH ~/sysconfig-backups/YYYY-MM-DD/etc/ /etc/
rsync -aAXH ~/sysconfig-backups/YYYY-MM-DD/config/ ~/.config/
rsync -aAXH ~/sysconfig-backups/YYYY-MM-DD/themes/ ~/.themes/
rsync -aAXH ~/sysconfig-backups/YYYY-MM-DD/icons/ ~/.icons/
cp ~/sysconfig-backups/YYYY-MM-DD/.gtkrc-2.0 ~/

# 3. Reboot
sudo reboot
```

> ⚠️ Always install packages **before** restoring configs. If a panel plugin package is missing, XFCE will show errors on first boot.

---

## 🖥️ Restore on a Different PC

> ⚠️ **Do NOT restore `/etc/` on a different machine.** It contains hardware-specific files that will break the other system:

| File | Why it's dangerous |
|------|--------------------|
| `/etc/fstab` | Different disk UUIDs — system won't boot |
| `/etc/hostname` | Will rename the other PC |
| `/etc/X11/` | Different GPU drivers may conflict |
| `/etc/mkinitcpio.conf` | Hardware specific |

**Safe restore on another PC — user configs only:**

```bash
rsync -aAXH /path/to/backup/config/ ~/.config/
rsync -aAXH /path/to/backup/themes/ ~/.themes/
rsync -aAXH /path/to/backup/icons/ ~/.icons/
cp /path/to/backup/.gtkrc-2.0 ~/
```

Your desktop will look **identical** — same theming, same panel, same shell. Just without the hardware-specific risks.

---

## ⚙️ System Info

Tested on:

```
OS      : EndeavourOS x86_64
Kernel  : Linux 6.19.6-arch1-1
DE      : Xfce4 4.20
WM      : Xfwm4 (X11)
Shell   : fish 4.5.0
CPU     : Intel Core i7-3770
GPU     : Intel HD Graphics 4000
```

---

## 📝 License

MIT — do whatever you want with it.

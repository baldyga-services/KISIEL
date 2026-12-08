# 01: Raspberry Pi base setup

**Goal:** headless Raspberry Pi 5 that accepts SSH keys only.

## 1. Raspberry Pi base

- **Generating key:** dedicated SSH key generation
- **Image:** Raspberry Pi OS Lite (no desktop), written with Raspberry Pi Imager
- **Login:** SSH key authentication only , pasting public key
- **Power:** set `usb_max_current_enable=1`, which allows uninterrupted system boot.

### SSH alias

In `~/.ssh/config` on the PC:

```
Host malina
    HostName <PI_IP>
    User <USER>
    IdentityFile ~/.ssh/id_ed25519_malina
    IdentitiesOnly yes
```

Now `ssh malina` is enough.

### Health checks

| Command | Shows |
|---|---|
| `df -h` | Disk space |
| `free -h` | Memory |
| `ip a` | Network interfaces and addresses |
| `systemctl --failed` | Failed services |
| `journalctl -p err -b` | Errors since boot |

## 2. Verifying that password login is disabled

Test from the PC, with key authentication switched off on the client:

```console
$ ssh -o PubkeyAuthentication=no <USER>@<PI_IP>
<USER>@<PI_IP>: Permission denied (publickey).
```

The server offers only `publickey`, so there is no password prompt.

Confirmed on the Pi:

```console
$ sudo sshd -T | grep -i passwordauthentication
passwordauthentication no
```

**Lesson:** a line starting with `#` in an SSH config file is a comment and has no effect. `sshd -T` shows the configuration that results from all the files and defaults.

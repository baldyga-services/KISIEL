# 02: Remote access with Tailscale

**Goal:** reach the Raspberry Pi from outside home without opening any router ports.

## Why Tailscale

Tailscale creates an encrypted private network (a "tailnet", built on WireGuard) between my own devices. Each device connects outward and gets a `100.x.y.z` address, so no port forwarding is needed.

## Setup

On the Pi:

```bash
curl -fsSL https://tailscale.com/install.sh -o install.sh
less install.sh        # review the script before running it
sh install.sh          # install
sudo tailscale up      # open the link and sign in
tailscale ip -4        # get 100.x address 
```

On the phone:

1. Installed Tailscale and signed in to the same tailnet.
2. Installed Termius and generated a new SSH key on the phone.
3. Added the phone's **public** key to `~/.ssh/authorized_keys` on the Pi.

Each device has its own key, so access for one can be removed without affecting the others.

## Test

With **Wi-Fi turned off** on the phone (mobile data only):

- Connected over SSH to the Pi's `100.x.y.z` address
- Ran `htop` and `df -h` successfully

The home address (`192.168.x.x`) only works inside the home network. The Tailscale address works from anywhere the tailnet is connected.

## Key expiry

Node keys expire after 180 days by default. Tagged devices have expiry disabled by default, and it can also be disabled per machine in the admin console.

To re-authenticate:

```bash
sudo tailscale up --force-reauth
```

**Caution:** do not run this over a Tailscale connection, because it can cut off the session. Use the local network.
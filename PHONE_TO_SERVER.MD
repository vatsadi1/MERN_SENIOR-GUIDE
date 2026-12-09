# Turn a Realme Narzo 20 Pro into a Backend Server

A complete setup guide using Termux, SSH, and a secure tunnel. No root required.

## 1. Overview

**What you will build:** your old phone runs your backend (Node.js, Python or similar) 24/7 on your home Wi-Fi. You manage it from your PC over SSH, deploy code with Git or rsync, and optionally expose it to the internet through Tailscale or Cloudflare Tunnel.

**Why this approach:** Termux gives you a real Linux-like environment on Android without rooting or unlocking the bootloader, so there is no warranty or brick risk.

**Honest expectations:**

- This is good for hobby projects, bots, personal APIs, testing and learning. It is not production-grade hosting.
- Android may still kill background processes occasionally, even after the fixes below. Always keep a restart path.
- The Narzo 20 Pro (MediaTek Helio G95, 6 or 8 GB RAM) is more than enough for small to medium APIs.
- Some native packages (for example certain Python or npm modules that compile C code) may fail to build on Termux. Check this early with your own dependencies.
- Android does not let apps use ports below 1024 without root. Use ports like 3000 or 8080.

## 2. What you need

- The Narzo 20 Pro with a working screen or at least working Wi-Fi and a way to operate it once.
- A charger and cable.
- Home Wi-Fi with access to your router's admin page.
- A PC (Windows, macOS or Linux) with a terminal. On Windows 10 and 11, PowerShell has the ssh command built in.
- Your backend code, ideally in a Git repository.
- Optional: a free Cloudflare account and a domain for a permanent public URL. A free Tailscale account for private remote access.

## 3. Phase 1: Prepare the phone

### 3.1 Software and storage

1. Update the phone: Settings, then Software Update.
2. Free up storage. Remove apps you do not need. Aim for at least 5 GB free.
3. Connect to your home Wi-Fi. Use the 5 GHz band if your signal is good, otherwise 2.4 GHz is fine.

### 3.2 Battery safety (important)

Old phone batteries can swell, and a phone on a charger 24/7 ages the battery faster.

- Check that the back cover is not bulging. If the battery is swollen, stop. Replace it or do not use the phone as a server.
- Keep the phone on a hard, open, ventilated surface. Never under a pillow or in a closed box.
- Use the original or a quality charger.
- If your phone has a battery protection or charge limit option in Settings, Battery, enable it. The exact option name varies by software version.
- Do not leave it unattended in a hot place. Heat is the main enemy.

### 3.3 Reserve a fixed local IP

So that the phone always has the same address on your network:

1. Find the phone's MAC address: Settings, About device, Status, Wi-Fi MAC address. If the phone uses Private or Randomized MAC for your network, turn that off for your home Wi-Fi: Settings, Wi-Fi, tap your network, Privacy or MAC type, use Device MAC.
2. Log in to your router admin page (commonly 192.168.1.1 or 192.168.0.1).
3. Find DHCP settings (often called Address Reservation, Static Lease or LAN DHCP). Bind the phone's MAC address to a fixed IP such as 192.168.1.50.
4. Reconnect the phone to Wi-Fi and confirm it gets that IP.

### 3.4 Developer options (needed later)

1. Settings, About device, tap Version (or Build number) 7 times.
2. Open Developer options and turn on **Stay awake** (screen stays on while charging). This helps reliability on some phones but is optional if the app settings in Phase 4 work well for you.

## 4. Phase 2: Install Termux

Important: do **not** use the Play Store version of Termux. It is outdated and broken. Use F-Droid or the official GitHub releases.

1. On the phone, open a browser and go to f-droid.org. Download and install the F-Droid app (allow install from unknown sources for the browser when asked).
2. In F-Droid, search and install:
   - **Termux**
   - **Termux:Boot** (for auto-start after reboot)
   - **Termux:API** is optional and not required for this guide.
3. All Termux apps must come from the same source (all F-Droid). Mixing sources causes signature errors.
4. Open Termux once so it finishes initialising. Then open **Termux:Boot** once, so Android registers it.

### 4.1 Stop Realme from killing Termux

Realme's software is aggressive about background apps. Do all of the following for **Termux** and **Termux:Boot**:

1. Settings, Apps, App management, Termux, Battery usage (or Battery): set to **Allow background activity** and **Allow auto-launch**. Choose unrestricted or do not optimise if offered.
2. Settings, Battery, More battery settings (name varies): turn off optimisation for Termux.
3. Open the Recent apps screen, then lock Termux (pull the app card down or tap the lock icon, depending on your software) so Clear All does not close it.
4. Pull down the Termux notification and tap **Acquire wakelock**. You will also run a command for this later.

Menu names differ slightly between software versions. The goal in every version is the same: no battery restriction, background allowed, auto-launch allowed.

## 5. Phase 3: Install packages and runtime

Open Termux and run:

```bash
pkg update -y && pkg upgrade -y
pkg install -y openssh git nano tmux curl wget rsync
termux-wake-lock
```

If asked about config files during upgrade, keep the default by pressing Enter.

Install your runtime. Choose what your backend uses:

```bash
# Node.js
pkg install -y nodejs
node -v && npm -v

# Python
pkg install -y python
python --version && pip --version

# Build tools (needed if packages compile native code)
pkg install -y clang make pkg-config binutils
```

Other runtimes exist in Termux (Go, Rust, PHP, OpenJDK and more). Search with `pkg search name`.

## 6. Phase 4: Set up SSH

Typing on a phone is painful. SSH lets you control the phone from your PC.

### 6.1 On the phone (Termux)

```bash
whoami          # note the username, for example u0_a287
passwd          # set a password for SSH login
sshd            # start the SSH server (port 8022)
ip addr show wlan0   # note the IP, for example 192.168.1.50
```

If `ip addr` is unavailable, run `pkg install -y iproute2` first, or check the IP in Wi-Fi settings.

### 6.2 On your PC

Replace the username and IP with yours:

```bash
ssh -p 8022 u0_a287@192.168.1.50
```

Type yes to accept the fingerprint, then enter the password. You now have a shell on the phone.

### 6.3 Switch to key login (recommended)

On your PC:

```bash
ssh-keygen -t ed25519
ssh-copy-id -p 8022 u0_a287@192.168.1.50
```

On Windows PowerShell, where ssh-copy-id may not exist, use:

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh -p 8022 u0_a287@192.168.1.50 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

Test that `ssh -p 8022 u0_a287@192.168.1.50` logs in without a password. Then disable password login on the phone:

```bash
nano $PREFIX/etc/ssh/sshd_config
# set:  PasswordAuthentication no
pkill sshd && sshd
```

Keep a working session open while doing this, so you can fix mistakes.

### 6.4 Optional: SSH config shortcut on your PC

Add to `~/.ssh/config`:

```
Host phone
  HostName 192.168.1.50
  Port 8022
  User u0_a287
```

Now you can just run `ssh phone`.

## 7. Phase 5: Upload your backend code

Pick one method. Git is the best for ongoing work.

### Option A: Git (recommended)

Push your project to GitHub or GitLab first. Then on the phone:

```bash
cd ~
git clone https://github.com/yourname/your-backend.git
cd your-backend
```

For a private repository, either use a personal access token in the URL when prompted, or add a deploy key:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/deploy_key
cat ~/.ssh/deploy_key.pub     # add this as a Deploy Key in the repository settings
```

To deploy updates later:

```bash
cd ~/your-backend && git pull && npm install && pm2 restart api
```

### Option B: SCP (one-off copy)

Run from your PC:

```bash
scp -P 8022 -r ./my-backend u0_a287@192.168.1.50:~/
```

Note that scp uses capital `-P` for the port. Avoid copying `node_modules` or virtual environments from your PC. Install dependencies on the phone instead, because the architecture (ARM) differs.

### Option C: rsync (repeatable deploys)

From your PC (rsync is installed on the phone in Phase 3):

```bash
rsync -avz --delete -e 'ssh -p 8022' \
  --exclude node_modules --exclude .git --exclude .env --exclude venv \
  ./my-backend/ u0_a287@192.168.1.50:~/my-backend/
```

The `--delete` flag removes files on the phone that no longer exist locally. Drop it if you are unsure.

### Environment variables and secrets

Never commit secrets. Create the file on the phone:

```bash
nano ~/my-backend/.env
chmod 600 ~/my-backend/.env
```

## 8. Phase 6: Run and test your backend

### 8.1 Install dependencies on the phone

```bash
cd ~/my-backend

# Node
npm install --omit=dev

# Python
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

If a package fails to build, install the build tools from Phase 3 and search `pkg search` for a prebuilt Termux version (for example numpy, pillow and similar often have a Termux package).

### 8.2 Make your app listen on all interfaces

Your app must bind to `0.0.0.0` (not only localhost), and a port of 1024 or higher.

```js
// Node / Express
app.listen(3000, '0.0.0.0', () => console.log('running'));
```

```python
# FastAPI with uvicorn
uvicorn app:app --host 0.0.0.0 --port 8000

# Flask
app.run(host='0.0.0.0', port=8000)
```

### 8.3 Test

```bash
node index.js     # or: python app.py
```

In a second SSH session on the phone:

```bash
curl http://localhost:3000
```

Then from your PC browser or terminal: `curl http://192.168.1.50:3000`. If it works from the phone but not from the PC, check that you bound to 0.0.0.0 and that both devices are on the same Wi-Fi and the router does not enable client or AP isolation.

## 9. Phase 7: Keep it running

### 9.1 Process manager

**Node (pm2):**

```bash
npm install -g pm2
pm2 start index.js --name api
pm2 save
pm2 status
pm2 logs api
```

**Python or anything else (tmux):**

```bash
tmux new -s api
source venv/bin/activate && uvicorn app:app --host 0.0.0.0 --port 8000
# detach: press Ctrl+B then D
tmux attach -t api   # reattach later
```

### 9.2 Auto-start after reboot

Create the boot script:

```bash
mkdir -p ~/.termux/boot
cat > ~/.termux/boot/start.sh << 'EOF'
#!/data/data/com.termux/files/usr/bin/sh
termux-wake-lock
sshd
sleep 10
pm2 resurrect
EOF
chmod +x ~/.termux/boot/start.sh
```

For a tmux-based Python app, replace the `pm2 resurrect` line with:

```bash
tmux new-session -d -s api 'cd ~/my-backend && . venv/bin/activate && uvicorn app:app --host 0.0.0.0 --port 8000'
```

You must have opened Termux:Boot once and granted background permissions (Phase 2). Test by rebooting the phone and checking that SSH connects and your API responds. After a reboot, Android requires the phone to be unlocked once before some apps start, depending on storage encryption. Test this and unlock the phone once after boot if needed.

### 9.3 Android 12 and above: phantom process killer

If your phone runs Android 12 or later, Android may kill Termux child processes with the message that a process was killed with signal 9. If you see this, run once from a PC with USB debugging enabled and ADB installed:

```bash
adb shell "settings put global settings_enable_monitor_phantom_procs false"
```

On some versions this setting is not available, in which case the alternative is:

```bash
adb shell "/system/bin/device_config set_sync_disabled_for_tests persistent"
adb shell "/system/bin/device_config put activity_manager max_phantom_processes 2147483647"
```

If your phone is on Android 11, you can skip this step.

### 9.4 Screen and heat

- Turn the screen brightness to minimum or let it time out. Keep the phone plugged in.
- If the phone gets hot, take it out of its case and improve airflow.

## 10. Phase 8: Access from outside your home

Most Indian home broadband and mobile connections (Jio, Airtel and others) sit behind CGNAT, which means classic port forwarding often does not work because you do not have a real public IP. Use one of the tunnels below, which work regardless.

### Option 1: Tailscale (private access, free)

Best if only you or your team need access.

1. Install the Tailscale app on the phone (Play Store) and sign in. Install Tailscale on your PC with the same account.
2. The phone gets a private address like 100.x.y.z. Check it in the Tailscale app.
3. From your PC, anywhere in the world: `ssh -p 8022 u0_a287@100.x.y.z` and `curl http://100.x.y.z:3000`.

Tailscale keeps working in the background, and Termux can still be reached. Also lock Tailscale from battery restrictions as you did for Termux.

### Option 2: Cloudflare Tunnel (public HTTPS, free)

Best if you want a public URL for your API.

**Quick test (temporary URL, changes each run):**

```bash
pkg install -y cloudflared
cloudflared tunnel --url http://localhost:3000
```

It prints a random trycloudflare.com URL that you can open from anywhere. Not for permanent use.

**Permanent URL on your own domain:**

1. Add your domain to Cloudflare (free plan) and change the nameservers at your registrar.
2. Cloudflare dashboard, Zero Trust, Networks, Tunnels, create a tunnel (type Cloudflared). Copy the token it shows.
3. In the tunnel's Public Hostname settings, add a hostname such as api.yourdomain.com pointing to `http://localhost:3000`.
4. On the phone, run:

```bash
cloudflared tunnel run --token YOUR_TOKEN
```

5. To keep it alive, run it under pm2 or add it to your boot script:

```bash
pm2 start 'cloudflared tunnel run --token YOUR_TOKEN' --name tunnel
pm2 save
```

Menu names in the Cloudflare dashboard change over time. If a step does not match, look for the Tunnels section and follow the on-screen wizard.

### Option 3: Port forwarding (only if you have a real public IP)

Check your router's WAN IP against what a site like whatismyip shows. If they match, you have a public IP and can forward a port to the phone's reserved IP. If they differ, you are behind CGNAT and should use a tunnel. Port forwarding exposes your phone to the internet, so only do it with HTTPS, authentication and updates in place.

## 11. Phase 9: Databases

| Database | Install | Notes |
| --- | --- | --- |
| SQLite | Built in to most runtimes | Easiest, lowest RAM, recommended to start |
| PostgreSQL | `pkg install postgresql` | Works, uses more RAM |
| MariaDB (MySQL compatible) | `pkg install mariadb` | Works, moderate RAM |
| Redis | `pkg install redis` | Fine for caching and queues |
| MongoDB | Not in the official Termux repository | Use a hosted option such as MongoDB Atlas instead |

**PostgreSQL quick start:**

```bash
pkg install -y postgresql
mkdir -p $PREFIX/var/lib/postgresql
initdb $PREFIX/var/lib/postgresql
pg_ctl -D $PREFIX/var/lib/postgresql -l ~/pg.log start
createdb mydb
psql mydb
```

**MariaDB quick start:**

```bash
pkg install -y mariadb
mysql_install_db
mysqld_safe &
mysql
```

Add the database start command to your boot script so it starts after a reboot. Databases corrupt if the phone loses power abruptly, so back up often.

## 12. Security checklist

- Use SSH keys and disable password login (Section 6.3).
- Never expose port 8022 to the internet. Reach SSH only through your home network or Tailscale.
- Run only the ports you need. Put real authentication on your API.
- Keep secrets in `.env` files with `chmod 600`, never in Git.
- Serve public traffic over HTTPS. Cloudflare Tunnel provides this automatically.
- Update regularly: `pkg update && pkg upgrade`, and update your app dependencies.
- Set a strong screen lock on the phone and enable Find My Device in case it is lost.
- Do not store sensitive personal data on a hobby server without encryption and backups.

## 13. Backup and maintenance

**Daily or weekly backup from your PC:**

```bash
rsync -avz -e 'ssh -p 8022' u0_a287@192.168.1.50:~/my-backend/data/ ./backup/
```

**Termux home folder snapshot (on the phone):**

```bash
tar -czf ~/backup-$(date +%F).tar.gz ~/my-backend
```

**Useful commands:**

| Task | Command |
| --- | --- |
| See running processes | `pm2 status` or `ps aux` |
| View app logs | `pm2 logs api` |
| Restart app | `pm2 restart api` |
| Check memory | `free -h` |
| Check disk | `df -h` |
| Check what listens on a port | `ss -tlnp` |

## 14. Troubleshooting

| Problem | Likely cause and fix |
| --- | --- |
| Cannot SSH from PC | Run `sshd` in Termux again. Confirm the IP, the username from `whoami` and port 8022. Make sure both devices are on the same Wi-Fi |
| SSH worked, now times out | The phone's IP changed or Wi-Fi sleeps. Set the DHCP reservation. Keep the wakelock on |
| App works on phone but not PC | App is bound to localhost. Bind to 0.0.0.0. Check router client isolation |
| Server stops after some hours | Battery optimisation or background restriction is still on. Recheck Section 4.1, run `termux-wake-lock` and apply Section 9.3 on Android 12 or later |
| Process killed with signal 9 | Phantom process killer. See Section 9.3 |
| npm or pip install fails | Install `clang make pkg-config`, look for a Termux package, or choose a pure-JavaScript or pure-Python alternative |
| Permission denied on port 80 or 443 | Ports below 1024 need root. Use a high port and a tunnel or reverse proxy |
| Does not start after reboot | Open Termux:Boot once, allow auto-launch, check the script is executable, unlock the phone once after boot |
| Cloudflare tunnel fails to connect | Check internet on the phone, update with `pkg upgrade`, and confirm the token and hostname mapping |
| Phone gets very hot or battery bulges | Unplug and stop using it as a server until the battery is replaced |

## 15. Final checklist

1. Battery is healthy, phone is cool and well ventilated.
2. Phone has a reserved local IP.
3. Termux and Termux:Boot installed from F-Droid, battery restrictions removed.
4. Packages and runtime installed, wakelock enabled.
5. SSH works from your PC with key login.
6. Backend code uploaded and dependencies installed on the phone.
7. App listens on 0.0.0.0 and a port of 1024 or higher, and responds to curl from your PC.
8. pm2 or tmux keeps it running, with a boot script tested by a reboot.
9. Remote access set up through Tailscale or Cloudflare Tunnel.
10. Secrets protected, backups scheduled.

## 16. Limits worth remembering

This setup depends on Android behaviour, which varies by software version, and Realme's menu names and options can differ from what is written here. If a menu item is named differently on your phone, look for the equivalent setting that removes battery restrictions and allows background activity and auto-start. For anything serious or customer-facing, move to a proper cloud server or VPS and keep the phone for testing and hobby use.

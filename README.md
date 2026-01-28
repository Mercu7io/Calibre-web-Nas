# Calibre-Web on Asustor NAS (Entware/ARMv7)

A battle-tested guide to installing **Calibre-Web** on older Asustor NAS devices (specifically ARMv7 models like the AS1002T) using **Entware**.

## 🎯 The Challenge
Running modern Python applications on older NAS hardware is difficult because:
1.  **Rust Compiler Missing:** The CPU cannot compile modern Python libraries (`cryptography`, `rpds-py`).
2.  **ABI Mismatch:** Standard pre-compiled wheels (PiWheels) often crash with `ImportError` due to kernel differences.
3.  **Permissions:** The standard `su` command often lacks the permissions required for startup scripts on Asustor ADM.

## 🛠 The Solution: The "Hybrid" Method
We use **Entware system packages** for the heavy, low-level libraries (`lxml`, `cryptography`) and **Pip/PiWheels** for the application code. This bypasses compilation entirely.

## 📋 Prerequisites
* **Root SSH Access** to your NAS.
* **Entware** installed (`opkg` command available).
* **User Account:** A non-root user (e.g., `mercutio`) to run the service.

---

## 🚀 Installation Guide

### Phase 1: Preparation (Run as Root)
Clean up any previous attempts and install the system-level dependencies.

```bash
# 1. Stop any running instance
/opt/etc/init.d/S99calibreweb stop

# 2. Clean old installation folders
rm -rf /volume1/home/calibre-web
rm -rf /home/mercutio/.calibre-web

# 3. Install System Dependencies via Entware (The "Heavy Lifters")
opkg update
opkg install python3 python3-pip python3-modules python3-dev gcc
opkg install python3-lxml python3-cryptography python3-cffi python3-six
opkg install sqlite3-cli git
pip3 install virtualenv
```

### Phase 2: Hybrid Installation (Run as Root)
We create a virtual environment that can "see" the system packages (--system-site-packages), but we also use pip to install the rest of the app.

```bash
# 1. Create Directory
mkdir -p /volume1/home/calibre-web
cd /volume1/home/calibre-web

# 2. Create Virtual Env (Crucial: Must access system packages)
virtualenv --system-site-packages venv

# 3. Upgrade Pip
./venv/bin/pip install --upgrade pip

# 4. Install Regex (Use PiWheels binary)
./venv/bin/pip install regex --prefer-binary --extra-index-url [https://www.piwheels.org/simple](https://www.piwheels.org/simple)

# 5. Install Safe Jsonschema (Pure Python, avoids Rust compilation)
./venv/bin/pip install "jsonschema<4.18"

# 6. Install Calibre-Web
# NOTE: This will temporarily install broken versions of lxml/crypto. We fix this in Phase 3.
./venv/bin/pip install "calibreweb[kobo]" --prefer-binary --extra-index-url [https://www.piwheels.org/simple](https://www.piwheels.org/simple)
```
### Phase 3: The Surgical Fix (Crucial)
Pip likely ignored our system packages and installed its own broken versions. We must delete them so Python falls back to the working Entware versions.

```bash
# 1. Remove broken venv libraries (forces fallback to /opt/lib/...)
rm -rf ./venv/lib/python3.11/site-packages/lxml*
rm -rf ./venv/lib/python3.11/site-packages/cryptography*
rm -rf ./venv/lib/python3.11/site-packages/cffi*

# 2. Patch requirements.txt
# Calibre-Web expects lxml < 5.4.0. Entware provides ~5.4.0+. We patch the check.
sed -i 's/<5.4.0/<6.0.0/g' ./venv/lib/python3.11/site-packages/calibreweb/requirements.txt

# 3. Fix Permissions (Give ownership to your user)
# Replace 'mercutio' with your actual username
chown -R mercutio:users /volume1/home/calibre-web
```


### Phase 4: Kepubify Setup
Required for on-the-fly conversion of books to Kobo format.

```Bash
mkdir -p /opt/kepubify
cd /opt/kepubify
wget [https://github.com/geek1011/kepubify/releases/download/v4.0.4/kepubify-linux-arm.tar.gz](https://github.com/geek1011/kepubify/releases/download/v4.0.4/kepubify-linux-arm.tar.gz)
tar -xzvf kepubify-linux-arm.tar.gz
chmod +x kepubify
```


⚙️ Service Configuration
1. Robust Startup Script
Standard su fails on Asustor. We use start-stop-daemon.

Create file: /opt/etc/init.d/S99calibreweb

```Bash
#!/bin/sh

# Configuration
USER="mercutio"  # <-- CHANGE THIS to your user
APP_DIR="/volume1/home/calibre-web"
DAEMON="$APP_DIR/venv/bin/cps"
DB_PATH="$APP_DIR/app.db"
LOGFILE="$APP_DIR/calibre-web.log"

# Command wrapper to handle logging redirection
CMD="$DAEMON -p $DB_PATH >> $LOGFILE 2>&1"

start() {
    echo -n "Starting Calibre-Web... "
    if pidof cps > /dev/null; then
        echo "Already running."
        exit 0
    fi
    # Use start-stop-daemon to handle user switching cleanly
    /opt/bin/start-stop-daemon -S -b -c $USER -x /bin/sh -- -c "$CMD"
    
    sleep 3
    if pidof cps > /dev/null; then
        echo "Success."
    else
        echo "Failed. Check $LOGFILE."
    fi
}

stop() {
    echo -n "Stopping Calibre-Web... "
    killall cps 2>/dev/null
    echo "Done."
}

case "$1" in
    start) start ;;
    stop) stop ;;
    restart) stop; sleep 2; start ;;
    *) echo "Usage: $0 {start|stop|restart}"; exit 1 ;;
esac
exit 0
```


Enable and Start:

```Bash
chmod +x /opt/etc/init.d/S99calibreweb
/opt/etc/init.d/S99calibreweb start
```

# 📲 Kobo Sync Setup
## 1. Web UI Configuration
Navigate to http://<NAS_IP>:8083.

Login (admin / admin123).

Go to Admin > Edit Basic Configuration.

Set Path to Kepubify: /opt/kepubify/kepubify.

Check Enable Kobo Sync.

Save.

## 2. Token Generation (Manual Injection)
If the "Create Token" button fails in the UI, inject the token directly into the database:

Bash
### 1. Stop server
/opt/etc/init.d/S99calibreweb stop

### 2. Add column (if missing) and set token
sqlite3 /volume1/home/calibre-web/app.db "ALTER TABLE user ADD COLUMN kobo_auth_token TEXT;"
sqlite3 /volume1/home/calibre-web/app.db "UPDATE user SET kobo_auth_token = 'my-secret-token-123' WHERE name = 'admin';"

### 3. Start server
/opt/etc/init.d/S99calibreweb start

## 3. Kobo Device Config
Connect your Kobo via USB and edit .kobo/Kobo/Kobo eReader.conf:

Ini, TOML
[OneStore]
api_endpoint=http://<NAS_IP>:8083/kobo/my-secret-token-123
Sync your device. You are done!

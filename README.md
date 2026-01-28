Calibre-Web on Asustor NAS (Entware/ARMv7)
A step-by-step guide to installing Calibre-Web on an Asustor NAS (specifically older ARMv7 models like AS1002T) using Entware.

🎯 The Challenge
Running modern Python apps on older NAS hardware is tricky because:

Compilation Issues: The CPU cannot compile complex Rust-based Python packages (like modern jsonschema).

System Library Conflicts: The Entware lxml library (v5.4.0) is newer than what Calibre-Web expects, causing it to crash or hide features.

Missing Modules: Standard python3-venv is often missing in Entware.

🛠 Prerequisites
Root Access: SSH access to your NAS.

Entware: Must be installed (opkg command available).

Basic Tools:

Bash
opkg install python3 python3-pip python3-modules gcc git sqlite3-cli
pip3 install virtualenv
🚀 Installation Guide
1. Clean Setup & Virtual Environment
We use virtualenv instead of venv to ensure full compatibility.

Bash
# 1. Create directory
mkdir -p /volume1/home/calibre-web
cd /volume1/home/calibre-web

# 2. Create virtual environment
virtualenv venv

# 3. Upgrade internal pip
./venv/bin/pip install --upgrade pip
2. Install Dependencies (The "Safe" Way)
We must avoid versions that require Rust compilation (rpds-py) and force the use of pre-compiled binaries (Wheels).

Bash
# 1. Install lxml using PiWheels (avoids compiling)
./venv/bin/pip install lxml --prefer-binary --extra-index-url https://www.piwheels.org/simple

# 2. Install "Safe" jsonschema (older Pure-Python version) to prevent Rust errors
./venv/bin/pip install "jsonschema<4.18"

# 3. Install Calibre-Web with Kobo support
./venv/bin/pip install "calibreweb[kobo]" --prefer-binary --extra-index-url https://www.piwheels.org/simple
3. Apply the LXML Patch
Calibre-Web will reject the system's lxml version (5.4.0) because it expects <5.4.0. We patch the requirement file to allow version 6.0.0.

Bash
sed -i 's/<5.4.0/<6.0.0/g' ./venv/lib/python3.11/site-packages/calibreweb/requirements.txt
⚙️ Configuration
1. Install Kepubify (For Kobo Conversion)
To convert books to kepub format on the fly.

Bash
mkdir -p /opt/kepubify
cd /opt/kepubify
# Download the ARM binary
wget https://github.com/geek1011/kepubify/releases/download/v4.0.4/kepubify-linux-arm.tar.gz
tar -xzvf kepubify-linux-arm.tar.gz
chmod +x kepubify
2. Create the Startup Script
This script ensures the app runs as your user (jeremy) and saves the database in the installation folder (not a hidden home folder).

File: /opt/etc/init.d/S99calibreweb

Bash
cat << 'EOF' > /opt/etc/init.d/S99calibreweb
#!/bin/sh

ENABLED=yes
PROCS=cps
# Force DB path with -p to avoid hidden .calibre-web folders
ARGS="-p /volume1/home/calibre-web/app.db"
PREARGS=""
DESC=$PROCS
PATH=/opt/bin:/opt/sbin:/usr/bin:/usr/sbin:/bin:/sbin

# Path to the executable in the virtual environment
DAEMON=/volume1/home/calibre-web/venv/bin/cps

# Run as specific user
RUN_AS=jeremy

. /opt/etc/init.d/rc.func
EOF
Make executable and start:

Bash
chmod +x /opt/etc/init.d/S99calibreweb
/opt/etc/init.d/S99calibreweb start
📲 Kobo Sync Setup
1. Enable Feature
Log in to the web interface (http://NAS_IP:8083).

Go to Admin > Edit Basic Configuration.

Set Path to Kepubify: /opt/kepubify/kepubify.

Under Feature Configuration, check Enable Kobo Sync. (If missing, check the Troubleshooting section below).

Click Save.

2. Generate Token (The Backdoor Method)
If the "Create Token" button in the web UI doesn't work (shows ...), inject it manually via SQLite.

Bash
# Stop server
/opt/etc/init.d/S99calibreweb stop

# Open DB
sqlite3 /volume1/home/calibre-web/app.db

# If the column is missing (migration failed), add it:
# ALTER TABLE user ADD COLUMN kobo_auth_token TEXT;

# Set the token manually
UPDATE user SET kobo_auth_token = 'my-secret-token-123' WHERE name = 'jeremy';
.exit

# Start server
/opt/etc/init.d/S99calibreweb start
3. Configure Kobo Device
Connect Kobo via USB and edit .kobo/Kobo/Kobo eReader.conf:

Ini, TOML
[OneStore]
api_endpoint=http://YOUR_NAS_IP:8083/kobo/my-secret-token-123
Sync your device and enjoy!

🐛 Troubleshooting
1. "Enable Kobo Sync" option is missing

Cause: Missing jsonschema or lxml version mismatch.

Fix: Ensure you installed jsonschema<4.18 and ran the sed patch command.

2. Logs say "Address already in use"

Cause: The server crashed but didn't release the port.

Fix: Find the zombie process netstat -nlp | grep 8083 and kill it kill -9 <PID>.

3. Logs say "Log path not valid"

Cause: The internal config points to a missing path.

Fix: Ignore it. The startup script handles logging to /volume1/home/calibre-web/calibre-web.log.

4. "Rust compiler" errors during pip install

Cause: Installing a new version of jsonschema or rpds-py.

Fix: You must stick to jsonschema<4.18. Do not upgrade this package.

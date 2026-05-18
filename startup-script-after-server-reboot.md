* Das hier lokal ausgeführt
* **./setup-autostart.sh test**
* installiert am Server (test) ein script, das ist weiter unten

```bash

#!/bin/bash

################################################################################
# undok Autostart Setup
#
# Installs a ~/undok-back/start.sh on the server and registers a @reboot
# cron entry so the backend restarts automatically after a server reboot.
#
# Requires: current.jar symlink in ~/undok-back/ (created by deploy scripts)
#
# Usage:
#   ./setup-autostart.sh         # both test and prod
#   ./setup-autostart.sh test
#   ./setup-autostart.sh prod
################################################################################

set -e

RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m'

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
CONFIG_FILE="$SCRIPT_DIR/deploy.config"

if [ ! -f "$CONFIG_FILE" ]; then
    echo -e "${RED}Error: deploy.config not found${NC}"
    exit 1
fi
source "$CONFIG_FILE"

ENVIRONMENT=${1:-both}

setup_autostart() {
    local server_user="$1"
    local server_host="$2"
    local spring_profile="$3"
    local label="$4"
    local server="$server_user@$server_host"

    echo ""
    echo -e "${GREEN}=== $label ($server) ===${NC}"

    # Resolve actual home directory on the server (~ is unreliable in cron paths)
    local home_dir
    home_dir=$(ssh "$server" 'echo $HOME')
    local backend_dir="$home_dir/undok-back"

    echo "Backend directory: $backend_dir"

    # Ensure the backend directory exists
    ssh "$server" "mkdir -p '$backend_dir'"

    # Resolve the full Java binary path so cron (which runs with a minimal PATH) can find it.
    local java_bin
    java_bin=$(ssh "$server" 'readlink -f "$(which java)" 2>/dev/null || true')
    if [ -z "$java_bin" ]; then
        echo -e "${RED}ERROR: java not found on $server — install Java before setting up autostart${NC}"
        exit 1
    fi
    echo "Java binary: $java_bin"

    # Write start.sh on the server.
    # Variables expanded *locally* ($backend_dir, $spring_profile, $java_bin) are intentional —
    # they hardcode the path/profile. Remote runtime variables use \$ to survive.
    echo -e "${YELLOW}Creating $backend_dir/start.sh ...${NC}"
    ssh "$server" "cat > '$backend_dir/start.sh'" << STARTSCRIPT
#!/bin/bash
cd "$backend_dir"

if [ -f backend.pid ] && kill -0 "\$(cat backend.pid)" 2>/dev/null; then
    echo "[\$(date '+%Y-%m-%d %H:%M:%S')] already running (PID: \$(cat backend.pid))" >> startup.log
    exit 0
fi

if [ ! -e current.jar ]; then
    echo "[\$(date '+%Y-%m-%d %H:%M:%S')] ERROR: current.jar not found in $backend_dir" >> startup.log
    exit 1
fi

nohup $java_bin -Dspring.profiles.active=$spring_profile -jar current.jar >> application.log 2>&1 &
PID=\$!
echo "\$PID" > backend.pid
echo "[\$(date '+%Y-%m-%d %H:%M:%S')] started (PID: \$PID, profile: $spring_profile)" >> startup.log
STARTSCRIPT

    ssh "$server" "chmod +x '$backend_dir/start.sh'"
    echo -e "${GREEN}✓ start.sh created${NC}"

    # Register @reboot cron entry (idempotent)
    local cron_cmd="@reboot sleep 30 && /bin/bash $backend_dir/start.sh"
    echo -e "${YELLOW}Updating crontab ...${NC}"
    ssh "$server" << CRONBLOCK
CURRENT=\$(crontab -l 2>/dev/null || true)
if echo "\$CURRENT" | grep -qF "$backend_dir/start.sh"; then
    echo "@reboot entry already present, no change"
else
    { [ -n "\$CURRENT" ] && echo "\$CURRENT"; echo "$cron_cmd"; } | crontab -
    echo "@reboot entry added"
fi
echo ""
echo "Crontab for \$(whoami):"
crontab -l
CRONBLOCK

    echo -e "${GREEN}✓ Done for $label${NC}"
}

if [[ "$ENVIRONMENT" == "test" || "$ENVIRONMENT" == "both" ]]; then
    setup_autostart "$TEST_SERVER_USER" "$TEST_SERVER_HOST" "test" "test"
fi

if [[ "$ENVIRONMENT" == "prod" || "$ENVIRONMENT" == "both" ]]; then
    setup_autostart "$PROD_SERVER_USER" "$PROD_SERVER_HOST" "prod" "production"
fi

echo ""
echo -e "${GREEN}Setup complete.${NC}"
echo "Autostart log after a reboot: ~/undok-back/startup.log on each server."
echo "To verify the cron entry later: ssh <server> 'crontab -l'"

```

wird am Server dann zu dem:

```bash
#!/bin/bash
cd "/home/pacs/udv00/users/dbdev/undok-back"

if [ -f backend.pid ] && kill -0 "$(cat backend.pid)" 2>/dev/null; then
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] already running (PID: $(cat backend.pid))" >> startup.log
    exit 0
fi

if [ ! -e current.jar ]; then
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] ERROR: current.jar not found in /home/pacs/udv00/users/dbdev/undok-back" >> startup.log
    exit 1
fi

nohup /usr/lib/jvm/java-17-openjdk-amd64/bin/java -Dspring.profiles.active=test -jar current.jar >> application.log 2>&1 &
PID=$!
echo "$PID" > backend.pid
echo "[$(date '+%Y-%m-%d %H:%M:%S')] started (PID: $PID, profile: test)" >> startup.log
```


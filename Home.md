Welcome to the linuxservermonitoring wiki!

The dashboard can show:

Hostname / OS
Kernel
Uptime
CPU usage
Load average
Memory / Swap
Disk usage
Mounted filesystems
Network traffic
Temperature
Top CPU processes
Auto-refresh every few seconds

1. Create the script

On your Linux server:#!/bin/bash

# ==========================================
# Linux System Information Dashboard
# ==========================================

REFRESH_INTERVAL=${1:-3}

# Colors
RESET='\033[0m'
BOLD='\033[1m'
GREEN='\033[32m'
CYAN='\033[36m'
YELLOW='\033[33m'
RED='\033[31m'

get_cpu_usage() {
    CPU=($(grep '^cpu ' /proc/stat))
    
    USER=${CPU[1]}
    NICE=${CPU[2]}
    SYSTEM=${CPU[3]}
    IDLE=${CPU[4]}
    IOWAIT=${CPU[5]}
    IRQ=${CPU[6]}
    SOFTIRQ=${CPU[7]}
    STEAL=${CPU[8]}

    TOTAL=$((USER + NICE + SYSTEM + IDLE + IOWAIT + IRQ + SOFTIRQ + STEAL))
    IDLE_TOTAL=$((IDLE + IOWAIT))

    sleep 0.5

    CPU=($(grep '^cpu ' /proc/stat))

    USER2=${CPU[1]}
    NICE2=${CPU[2]}
    SYSTEM2=${CPU[3]}
    IDLE2=${CPU[4]}
    IOWAIT2=${CPU[5]}
    IRQ2=${CPU[6]}
    SOFTIRQ2=${CPU[7]}
    STEAL2=${CPU[8]}

    TOTAL2=$((USER2 + NICE2 + SYSTEM2 + IDLE2 + IOWAIT2 + IRQ2 + SOFTIRQ2 + STEAL2))
    IDLE_TOTAL2=$((IDLE2 + IOWAIT2))

    TOTAL_DIFF=$((TOTAL2 - TOTAL))
    IDLE_DIFF=$((IDLE_TOTAL2 - IDLE_TOTAL))

    CPU_USAGE=$((100 * (TOTAL_DIFF - IDLE_DIFF) / TOTAL_DIFF))

    echo "${CPU_USAGE}%"
}

get_memory() {
    free -h
}

get_disk() {
    df -hT | grep -vE 'tmpfs|devtmpfs|overlay'
}

get_network() {
    echo "Interface        RX        TX"

    for interface in /sys/class/net/*; do
        IFACE=$(basename "$interface")

        [[ "$IFACE" == "lo" ]] && continue

        RX=$(cat "$interface/statistics/rx_bytes" 2>/dev/null)
        TX=$(cat "$interface/statistics/tx_bytes" 2>/dev/null)

        RX_MB=$(awk "BEGIN {printf \"%.2f\", $RX/1024/1024}")
        TX_MB=$(awk "BEGIN {printf \"%.2f\", $TX/1024/1024}")

        printf "%-15s %-8s MB %-8s MB\n" "$IFACE" "$RX_MB" "$TX_MB"
    done
}

get_temperature() {

    if command -v sensors >/dev/null 2>&1; then
        sensors 2>/dev/null | grep -E 'Core|Package|Tctl|temp' | head -10
    else
        echo "Temperature sensors not installed"
        echo "Install with: dnf install lm_sensors -y"
    fi
}

while true
do
    clear

    echo -e "${CYAN}${BOLD}"
    echo "=============================================================="
    echo "              LINUX SYSTEM INFORMATION DASHBOARD"
    echo "=============================================================="
    echo -e "${RESET}"

    echo -e "${YELLOW}${BOLD}[ HOST INFORMATION ]${RESET}"

    echo "Hostname       : $(hostname)"
    echo "OS             : $(grep '^PRETTY_NAME=' /etc/os-release | cut -d= -f2- | tr -d '"')"
    echo "Kernel         : $(uname -r)"
    echo "Architecture   : $(uname -m)"
    echo "Uptime         : $(uptime -p)"
    echo

    echo -e "${YELLOW}${BOLD}[ CPU ]${RESET}"

    echo "CPU Usage      : $(get_cpu_usage)"
    echo "Load Average   : $(awk '{print $1,$2,$3}' /proc/loadavg)"
    echo "CPU Cores      : $(nproc)"
    echo

    echo -e "${YELLOW}${BOLD}[ MEMORY ]${RESET}"

    free -h
    echo

    echo -e "${YELLOW}${BOLD}[ DISK ]${RESET}"

    df -hT | grep -vE 'tmpfs|devtmpfs|overlay'
    echo

    echo -e "${YELLOW}${BOLD}[ NETWORK ]${RESET}"

    get_network
    echo

    echo -e "${YELLOW}${BOLD}[ TEMPERATURE ]${RESET}"

    get_temperature
    echo

    echo -e "${YELLOW}${BOLD}[ TOP PROCESSES - CPU ]${RESET}"

    ps -eo pid,user,comm,%cpu,%mem --sort=-%cpu | head -11
    echo

    echo -e "${GREEN}Refreshing every ${REFRESH_INTERVAL} seconds..."
    echo "Press CTRL+C to exit.${RESET}"

    sleep "$REFRESH_INTERVAL"
done

mkdir -p ~/linux-dashboard
cd ~/linux-dashboard


vi sysdash.sh
put this inside





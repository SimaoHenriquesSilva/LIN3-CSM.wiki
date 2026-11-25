# Installation
## Clone du repo
```bash
git clone https://github.com/SimaoHenriquesSilva/LIN3-CSM.git
```
## Lancer le script
```bash
sudo LIN3-CSM/cli-lin-chrony.sh
```
# Gestion service

## NTP service
```bash
sudo systemctl status chrony
```
## Sources own server
```bash
sudo chronyc sources
```
## Stratum
```bash
chronyc tracking
```
## NTP file
```bash
sudo nano /etc/chrony/chrony.conf
```
## Logs
```bash
journalctl -u chrony -n 50 --no-pager
```

## Timezone
```bash
timedatectl
```
## Tcpdump
```bash
sudo tcpdump -ni ens5 udp port 123
```

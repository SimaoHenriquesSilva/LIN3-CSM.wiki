# Installation service
## Clone du repo
```bash
git clone https://github.com/SimaoHenriquesSilva/LIN3-CSM.git
```
## Lancer le script
```bash
sudo LIN3-CSM/cli-lin-chrony.sh
```
# Gestion service
## Voir le stratum
```bash
chronyc tracking
```
## Logs
```bash
journalctl -u chrony -n 50 --no-pager
```
## Script
```bash
#!/usr/bin/env bash
set -e

cat > /etc/chrony/chrony.conf <<'EOF'
# Fichier de configuration Chrony
server 10.0.3.10 prefer iburst minpoll 5 maxpoll 5
server 10.0.3.11 iburst minpoll 5 maxpoll 5
driftfile /var/lib/chrony/chrony.drift
makestep 1 3
rtcsync
logdir /var/log/chrony
log tracking measurements statistics
EOF

systemctl restart chrony
chronyc sources
```
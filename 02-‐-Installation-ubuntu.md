# Installation service
## Clone du repo
```bash
git clone https://github.com/SimaoHenriquesSilva/LIN3-CSM.git
```
## Lancer le script
```bash
sudo LIN3-CSM/cli-lin-chrony.sh
```
## Status service
```bash
sudo systemctl status chrony
```
# Gestion service
## Stratum
```bash
chronyc tracking
```
## Logs
```bash
journalctl -u chrony -n 50 --no-pager
```
## Sources
```bash
sudo chronyc sources
```
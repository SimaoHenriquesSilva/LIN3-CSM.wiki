```bash
sudo nano /etc/chrony/chrony.conf
```
```bash
#Fichier de configuration Chrony
server 10.229.38.170 prefer
server 10.229.38.172
driftfile /var/lib/chrony/chrony.drift
makestep 1 3
rtcsync
logdir /var/log/chrony
log tracking measurements statistics
```
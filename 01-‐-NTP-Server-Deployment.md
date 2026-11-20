# Serveur NTP Debian (chrony)

| Élément | Valeur |
|---|---|
| Hostname | `NTP-SRV-LIN` |
| IP | `10.229.38.170/20` |
| Passerelle | `10.229.32.1` |
| DNS | `10.229.60.22`, `10.229.28.22` |
| Source primaire | `ntp11.metas.ch` |
| Source secondaire | `ch.pool.ntp.org` |
| Stratum | 2 |
| Réseau autorisé | `10.229.32.0/20` |
| Fuseau | `Europe/Zurich` |

## 1. NTP is a service

```bash
sudo apt update && sudo apt install -y chrony
sudo systemctl enable --now chrony
systemctl is-active chrony; systemctl is-enabled chrony
```

```text
active
enabled
```

## 2. Serveurs primaires cohérents avec la position géographique

`ntp11.metas.ch` (METAS, institut fédéral de métrologie, Suisse) en primaire, `ch.pool.ntp.org` (pool suisse) en secondaire.

```bash
chronyc sources -v
```

```text
  .-- Source mode  '^' = server, '=' = peer, '#' = local clock.
 / .- Source state '*' = current best, '+' = combined, '-' = not combined,
| /             'x' = may be in error, '~' = too variable, '?' = unusable.
||                                                 .- xxxx [ yyyy ] +/- zzzz
||      Reachability register (octal) -.           |  xxxx = adjusted offset,
||      Log2(Polling interval) --.      |          |  yyyy = measured offset,
||                                \     |          |  zzzz = estimated error.
||                                 |    |           \
MS Name/IP address         Stratum Poll Reach LastRx Last sample
===============================================================================
^* t2.time.ir2.yahoo.com         2   6   377    54    +64us[  +61us] +/- 1000us
^- meg.magnet.ie                 2   6   377    54   -446us[ -449us] +/-   20ms
^+ t1.time.ir2.yahoo.com         2   6   377    53    +24us[  +24us] +/- 1939us
^- chris.magnet.ie               2   6   377    52    -59us[  -59us] +/-   28ms
```

## 3. Stratum = 2

```bash
chronyc tracking | grep Stratum
```

```text
Stratum         : 2
```

METAS est en stratum 1, le serveur synchronisé sur lui est donc en stratum 2.

## 4. Fichier NTP

Fichier édité avec `sudo nano /etc/chrony/chrony.conf`. Contenu final :

```bash
grep -vE '^\s*(#|$)' /etc/chrony/chrony.conf
```

```text
server ntp11.metas.ch
pool ch.pool.ntp.org maxsources 2
driftfile /var/lib/chrony/chrony.drift
makestep 1 3
rtcsync
allow 10.229.32.0/20
logdir /var/log/chrony
log tracking measurements statistics
```

- **Anciennes sources supprimées** : aucune autre ligne `server`, `pool` ou `sourcedir` dans le fichier.
- **Restriction de sous-réseau** : `allow 10.229.32.0/20`.
- **Config propre** : aucun commentaire ni reste de test (commande ci-dessus, sans lignes commentées ni vides).
- **iburst non activé** :

```bash
grep iburst /etc/chrony/chrony.conf
```

```text
```

Aucune sortie : `iburst` est absent.

## 5. Logs disponibles et cohérents

```bash
sudo ls /var/log/chrony
sudo tail -n 5 /var/log/chrony/tracking.log
```

```text
measurements.log  statistics.log  tracking.log
   Date (UTC) Time     IP Address   St   Freq ppm   Skew ppm     Offset L Co  Offset sd Rem. corr. Root delay Root disp. Max. error
===================================================================================================================================
2026-11-11 14:24:33 0.0.0.0          0      8.167     11.168  0.000e+00 ?  0  0.000e+00 -9.477e-17  1.000e+00  1.000e+00  1.500e+00
2026-11-11 14:26:43 195.176.26.204   2      8.170     11.816  2.103e-03 N  1  7.609e-05 -1.536e-09  8.504e-03  2.014e-04  1.500e+00
2026-11-11 14:27:48 195.176.26.204   2      8.840     18.048 -1.046e-04 N  2  2.555e-04 -5.485e-10  8.486e-03  2.339e-04  7.614e-03
```

Cohérence : la 1re ligne (`0.0.0.0`, stratum 0) est le démarrage avant synchro, puis `195.176.26.204` (METAS) en stratum 2, avec un offset qui passe de 2 ms à 0,1 ms. Les dates sont en UTC.

## 6. Fuseau horaire

```bash
sudo timedatectl set-timezone Europe/Zurich
timedatectl | grep "Time zone"
```

```text
                Time zone: Europe/Zurich (CET, +0100)
```

## 7. Serveur secondaire (failover)

Le pool `ch.pool.ntp.org maxsources 2` est configuré en plus de `ntp11.metas.ch` (voir point 4). Chrony bascule automatiquement sur une autre source si la première devient indisponible.

```bash
chronyc sources
```

```text
MS Name/IP address         Stratum Poll Reach LastRx Last sample
===============================================================================
^* ntp11.metas.ch                1   6    37    57    -24us[ -113us] +/- 4744us
^- dataway.ch                    2   6    37    54   +289us[ +289us] +/-   60ms
^- bart.nexellent.net            2   6    37    55  -5863us[-5863us] +/-   37ms
```

## 8. Preuve du dialogue avec le serveur de temps

```bash
chronyc sources -v
chronyc tracking
```

```text
  .-- Source mode  '^' = server, '=' = peer, '#' = local clock.
 / .- Source state '*' = current best, '+' = combined, '-' = not combined,
| /             'x' = may be in error, '~' = too variable, '?' = unusable.
||                                                 .- xxxx [ yyyy ] +/- zzzz
||      Reachability register (octal) -.           |  xxxx = adjusted offset,
||      Log2(Polling interval) --.      |          |  yyyy = measured offset,
||                                \     |          |  zzzz = estimated error.
||                                 |    |           \
MS Name/IP address         Stratum Poll Reach LastRx Last sample
===============================================================================
^* ntp11.metas.ch                1   6    37    25    -24us[ -113us] +/- 4744us
^- dataway.ch                    2   6    37    22   +289us[ +289us] +/-   60ms
^- bart.nexellent.net            2   6    37    23  -5863us[-5863us] +/-   37ms
Reference ID    : C3B01ACC (ntp11.metas.ch)
Stratum         : 2
Ref time (UTC)  : Mon Nov 16 10:55:57 2026
System time     : 0.000074244 seconds slow of NTP time
Last offset     : -0.000089228 seconds
RMS offset      : 0.000089228 seconds
Frequency       : 10.788 ppm fast
Residual freq   : -1.254 ppm
Skew            : 0.252 ppm
Root delay      : 0.009181583 seconds
Root dispersion : 0.000302354 seconds
Update interval : 64.6 seconds
Leap status     : Normal
```

## 9. Preuve des requêtes entrantes (Win et Lin)

```bash
sudo chronyc clients
```

```text
Hostname                      NTP   Drop Int IntL Last     Cmd   Drop Int  Last
===============================================================================
localhost                       0      0   -   -     -      22      0   4  261m
10.229.38.173                  67      0   9   -   380       0      0   -     -
10.229.38.172                  31      0  10   -   852       0      0   -     -
```

```bash
sudo tcpdump -ni ens5 udp port 123
```

```text
15:27:27.013366 IP 10.0.3.11.123 > 10.0.3.10.123: NTPv3, Client, length 48
15:27:27.013492 IP 10.0.3.10.123 > 10.0.3.11.123: NTPv3, Server, length 48
15:28:10.516687 IP 10.0.3.12.54325 > 10.0.3.10.123: NTPv4, Client, length 48
15:28:10.516809 IP 10.0.3.10.123 > 10.0.3.12.54325: NTPv4, Server, length 48
```

`10.0.3.11` (Windows) et `10.0.3.12` (Linux) envoient des requêtes `Client` au serveur `10.0.3.10`, qui répond à chacune par un paquet `Server`.


---

## Scénario : décalage de -10 minutes

**Given** : authentifié sur le serveur de temps.
**When** : l'heure est décalée de -10 minutes, puis le service NTP est redémarré.
**Then** : après quelques minutes, l'heure est de nouveau synchronisée.

```bash
date
sudo date -s "10 minutes ago"
date
sudo systemctl restart chrony
chronyc tracking | grep -E "Stratum|System time"
sudo tail -n 5 /var/log/chrony/tracking.log
```

```text
$ date
Wed 18 Nov 15:09:51 CET 2026

$ sudo date -s "10 minutes ago"
Wed 18 Nov 15:00:00 CET 2026

$ date
Wed 18 Nov 15:00:01 CET 2026

$ sudo systemctl restart chrony

$ chronyc tracking | grep -E "Stratum|System time"
Stratum         : 0
System time     : 0.000000000 seconds fast of NTP time

$ sudo tail -n 5 /var/log/chrony/tracking.log
2026-11-18 14:00:05 0.0.0.0          0     10.481      0.107  0.000e+00 ?  0  0.000e+00  1.449e-13  8.227e-03  1.009e-03  5.467e-03
===================================================================================================================================
   Date (UTC) Time     IP Address   St   Freq ppm   Skew ppm     Offset L Co  Offset sd Rem. corr. Root delay Root disp. Max. error
===================================================================================================================================
2026-11-18 14:00:05 0.0.0.0          0     10.481      0.107  0.000e+00 ?  0  0.000e+00 -1.358e-16  1.000e+00  1.000e+00  1.500e+00

$ date
Wed 18 Nov 15:00:20 CET 2026

$ date
Wed 18 Nov 15:01:25 CET 2026

$ date
Wed 18 Nov 15:02:02 CET 2026

$ date
Wed 18 Nov 15:12:39 CET 2026
```

### Preuve de la resynchronisation

```bash
chronyc tracking | grep -E "Reference ID|Stratum|System time|Leap status"
sudo journalctl -u chrony --no-pager | grep -i "stepped"
```

```text
Reference ID    : C3B01ACC (ntp11.metas.ch)
Stratum         : 2
System time     : 0.000083674 seconds slow of NTP time
Leap status     : Normal
Nov 18 15:12:15 NTP-SRV-LIN chronyd[2224]: System clock was stepped by 599.999963 seconds
```

Chrony a corrigé l'écart de 10 minutes (599,99 s) d'un seul saut à 15:12:15, puis le serveur est repassé en `Stratum 2`, synchronisé sur `ntp11.metas.ch` (`Leap status : Normal`).

## 10. Lancement du script d'automatisation du serveur

### Installation de git + clone du repo

```bash
sudo apt install -y git
git clone https://github.com/SimaoHenriquesSilva/LIN3-CSM.git
```
### Lancement du script

```bash
cd LIN3-CSM
chmod +x setup-ntp.sh
sudo ./setup-ntp.sh
```

## 11. Explication sur le choix des serveurs NTP

On récupère les IP de `ie.pool.ntp.org`, on garde celles en stratum 2, puis on mesure le RTT pour retenir les 4 plus proches.

### IP du pool + filtre stratum 2

Le stratum est l'octet n°2 de la réponse NTP. Requête en Python 3 (rien à installer) :

```bash
for n in 0 1 2 3; do getent ahostsv4 "$n.ie.pool.ntp.org" | awk '{print $1}'; done | sort -u | python3 -c '
import sys, socket
for ip in sys.stdin.read().split():
    try:
        s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM); s.settimeout(1)
        s.sendto(b"\x1b" + 47 * b"\0", (ip, 123))
        if s.recvfrom(48)[0][1] == 2: print(ip)
    except Exception: pass'
```

Résultat : 11 IP en stratum 2.

```bash
NTP_SERVERS="188.125.64.6 188.125.64.7 193.1.15.9 193.1.208.194 193.1.208.195 193.1.236.75 80.93.17.197 81.17.250.2 85.91.1.164 85.91.1.180 89.234.64.77"
```

### Mesurer la latence

Même requête, avec le temps de réponse en ms, puis `sort -n` : le plus petit est le plus proche.

```bash
for ip in $NTP_SERVERS; do
  python3 - "$ip" <<'PY'
import sys, socket, time
ip = sys.argv[1]
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM); s.settimeout(1)
t = time.monotonic()
try:
    s.sendto(b"\x1b" + 47 * b"\0", (ip, 123)); s.recvfrom(48)
    print(f"{(time.monotonic() - t) * 1000:.1f} {ip}")
except Exception: pass
PY
done | sort -n
```

### Résultat retenu (4 sources max)

| RTT | IP |
|---|---|
| 0,8 – 1,2 ms | 188.125.64.7 |
| 0,8 – 1,2 ms | 188.125.64.6 |
| 1,4 – 1,5 ms | 89.234.64.77 |
| 1,2 – 1,6 ms | 80.93.17.197 |


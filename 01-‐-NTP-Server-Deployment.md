# Serveur NTP Debian (chrony)

| Élément | Valeur |
|---|---|
| Hostname | `NTP-SRV-LIN` |
| IP | `10.0.3.10/28` |
| Pool primaire | `ie.pool.ntp.org` |
| Stratum | 3 |
| Fuseau | `Europe/Zurich` |

## 1. NTP is a service

```bash
sudo apt update && sudo apt install -y chrony
sudo systemctl enable --now chrony
systemctl is-active chrony; systemctl is-enabled chrony
sudo systemctl status chrony
```

```text
active
enabled
```

## 2. Serveurs primaires cohérents avec la position géographique

`ie.pool.ntp.org` est le pool de serveur NTP irlandais.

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

```bash
exec 3<>/dev/tcp/whois.ripe.net/43
echo "193.1.15.9" >&3
cat <&3 | grep -iE 'netname|country|descr'
exec 3<&-
```

## 3. Stratum = 2

Le stratum était un stratum 2 avec les serveurs NTP suisse mais en irlande aucun stratum 1 n'est disponible donc impossible d'avoir du stratum.

```bash
chronyc tracking | grep Stratum
```

Stratum serveurs NTP suisse
```text
Stratum         : 2
```

Stratum serveurs NTP irlandais
```text
Stratum         : 3
```


## 4. Fichier NTP

Fichier édité avec `sudo nano /etc/chrony/chrony.conf`. Contenu final :

```bash
grep -vE '^\s*(#|$)' /etc/chrony/chrony.conf
```

```text
pool ie.pool.ntp.org maxsources 4
driftfile /var/lib/chrony/chrony.drift
makestep 1 3
rtcsync
allow 10.0.3.0/28
logdir /var/log/chrony
log tracking measurements statistics
```

- **Anciennes sources supprimées** : aucune autre ligne `server`, `pool` ou `sourcedir` dans le fichier.
- **Restriction de sous-réseau** : `allow 10.0.3.0/28`.
- **Config propre** : aucun commentaire ni reste de test (commande ci-dessus, sans lignes commentées ni vides).
- **iburst non activé** : aucune directive `iburst` dans le fichier :

```bash
grep iburst /etc/chrony/chrony.conf
```

```text
```

Aucune sortie : `iburst` est absent.

## 5. Logs disponibles et cohérents

Logs de chrony :
```bash
sudo ls /var/log/chrony
sudo tail -n 5 /var/log/chrony/tracking.log
```
```text
measurements.log  statistics.log  tracking.log
2026-11-20 14:47:24 188.125.64.7     3     -4.204      0.195 -8.046e-05 N  2  7.515e-05  1.282e-05  9.476e-04  4.739e-04  1.093e-03
2026-11-20 14:48:28 188.125.64.7     3     -4.238      0.157 -2.616e-05 N  2  6.520e-05  1.709e-05  1.028e-03  3.389e-04  1.119e-03
2026-11-20 14:49:33 188.125.64.7     3     -4.255      0.130 -7.998e-06 N  2  4.814e-05  2.396e-05  1.028e-03  3.462e-04  9.718e-04
2026-11-20 14:50:38 188.125.64.7     3     -4.266      0.116 -3.379e-06 N  2  6.054e-05  1.774e-05  1.028e-03  3.540e-04  9.663e-04
2026-11-20 14:51:43 188.125.64.7     3     -4.278      0.110 -3.218e-06 N  2  6.757e-05  1.624e-05  1.028e-03  3.599e-04  9.618e-04
```
Le journal tracking.log confirme que le serveur NTP-SRV-LIN fonctionne en Stratum 3. Le décalage horaire se stabilise progressivement autour de -4,308 secondes, tandis que l'incertitude diminue de 0,104 à 0,055 seconde entre les dernières mesures, ce qui témoigne d'une amélioration de la stabilité de la synchronisation.

Logs du service chrony :
```bash
systemctl status chrony
journalctl -u chrony --since "1 hour ago"
journalctl -u chrony -f #permet de voir en direct
```

## 6. Fuseau horaire

```bash
timedatectl | grep "Time zone"
```

```text
Time zone: Europe/Dublin (GMT, +0000)
```

## 7. Serveur secondaire (failover)

Le pool 'ie.pool.ntp.org' maxsources 4 est configuré en complément des serveurs NTP principaux. Chrony sélectionne automatiquement les sources disponibles et peut basculer vers une autre source en cas d'indisponibilité de l'une d'entre elles.

```bash
chronyc sources
```

```text
MS Name/IP address         Stratum Poll Reach LastRx Last sample
===============================================================================
^* t2.time.ir2.yahoo.com         2   7   377    94  +2192ns[+3669ns] +/-  813us
^- meg.magnet.ie                 2   8   377    99   -356us[ -355us] +/-   18ms
^+ t1.time.ir2.yahoo.com         2   8   377    96    +47us[  +48us] +/- 1914us
^- chris.magnet.ie               2   8   377    93  +9503ns[+9503ns] +/-   44ms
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
^* t2.time.ir2.yahoo.com         2   7   377   106  +2192ns[+3669ns] +/-  813us
^- meg.magnet.ie                 2   8   377   111   -356us[ -355us] +/-   18ms
^+ t1.time.ir2.yahoo.com         2   8   377   108    +47us[  +48us] +/- 1914us
^- chris.magnet.ie               2   8   377   105  +9503ns[+9503ns] +/-   44ms
Reference ID    : BC7D4007 (t2.time.ir2.yahoo.com)
Stratum         : 3
Ref time (UTC)  : Fri Nov 20 15:01:26 2026
System time     : 0.000004826 seconds fast of NTP time
Last offset     : +0.000001477 seconds
RMS offset      : 0.000042087 seconds
Frequency       : 4.308 ppm slow
Residual freq   : +0.000 ppm
Skew            : 0.055 ppm
Root delay      : 0.001015037 seconds
Root dispersion : 0.000430376 seconds
Update interval : 129.4 seconds
Leap status     : Normal
```

## 9. Preuve des requêtes entrantes (Win et Lin)

```bash
sudo chronyc clients
```

```text
Hostname                      NTP   Drop Int IntL Last     Cmd   Drop Int  Last
===============================================================================
10.0.3.12                      61      0   5   -     9       0      0   -     -
10.0.3.11                      28      0   8   -    68       0      0   -     -
localhost                       0      0   -   -     -      28      0   4    31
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

TCPdump uniquement avec l'interne :
```bash
sudo tcpdump -ni ens5 udp port 123 and src net 10.0.3.0/28 and dst net 10.0.3.0/28
```

TCPdump uniquement avec l'externe:
```bash
sudo tcpdump -ni ens5 udp port 123 and not dst net 10.0.3.0/28 and not src net 10.0.3.0/28
```

Pour savoir d'ou vienne les IP qui communique avec le serveur :
```bash
getent hosts "IP vu dans le TCPdump"
```
```bash
chronyc sources -n
```

```bash
chronyc -N sources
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
Wed 18 Nov 15:10:00 CET 2026

$ sudo date -s "10 minutes ago"
Fri Nov 20 14:55:32 GMT 2026

$ sudo systemctl restart chrony

$ chronyc tracking | grep -E "Stratum|System time"
Stratum         : 0
System time     : 0.000000000 seconds fast of NTP time

$ sudo tail -n 5 /var/log/chrony/tracking.log
2026-11-20 14:55:06 0.0.0.0          0     -4.313      0.051  0.000e+00 ?  0  0.000e+00  7.385e-17  1.000e+00  1.000e+00  1.500e+00
===================================================================================================================================
   Date (UTC) Time     IP Address   St   Freq ppm   Skew ppm     Offset L Co  Offset sd Rem. corr. Root delay Root disp. Max. error
===================================================================================================================================
2026-11-20 14:56:19 0.0.0.0          0     -4.313      0.051  0.000e+00 ?  0  0.000e+00  3.964e-17  1.000e+00  1.000e+00  1.500e+00

$ date
Fri Nov 20 15:08:54 GMT 2026

```

Preuve de la resynchronisation

```bash
chronyc tracking | grep -E "Reference ID|Stratum|System time|Leap status"
sudo journalctl -u chrony --no-pager | grep -i "stepped"
```

```text
Reference ID    : BC7D4007 (t2.time.ir2.yahoo.com)
Stratum         : 3
System time     : 0.000000000 seconds slow of NTP time
Leap status     : Normal
Nov 20 15:08:30 NTP-SRV-LIN chronyd[3604]: System clock was stepped by 600.000136 seconds
```

Chrony a détecté le décalage horaire de 10 minutes et a corrigé l'horloge système par un saut de 600 secondes. Après la correction, le serveur NTP-SRV-LIN a retrouvé une synchronisation opérationnelle en Stratum 3, en utilisant ses sources NTP de Stratum 2 (t2.time.ir2.yahoo.com), avec un état Leap status : Normal.

## 10. Lancement du script d'automatisation du serveur

Installation de git + clone du repo

```bash
sudo apt update
sudo apt install -y git
git clone https://github.com/SimaoHenriquesSilva/LIN3-CSM.git
```
Lancement du script

```bash
cd LIN3-CSM
chmod +x setup-ntp.sh
sudo ./setup-ntp.sh
```

## 11. Explication sur le choix des serveurs NTP 
*Pas utiliser car nécessite de mettre les IP en brutes ce qui n'est pas une bonne pratique*

On récupère les IP de `ie.pool.ntp.org`, on garde celles en stratum 2, puis on mesure le RTT pour retenir les 4 plus proches.

IP du pool + filtre stratum 2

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

Mesurer la latence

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

Résultat retenu (4 sources max)

| RTT | IP |
|---|---|
| 0,8 – 1,2 ms | 188.125.64.7 |
| 0,8 – 1,2 ms | 188.125.64.6 |
| 1,4 – 1,5 ms | 89.234.64.77 |
| 1,2 – 1,6 ms | 80.93.17.197 |


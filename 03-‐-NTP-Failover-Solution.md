# NTP sur Windows Server (serveur de secours)

Windows Server se synchronise sur Debian (`10.0.3.10`) et sert aussi l'heure aux clients (Ubuntu) en secours. Si Debian tombe, Windows se rabat sur `ch.pool.ntp.org` et continue de servir l'heure.


## 1. Configuration manuelle

PowerShell en administrateur.

### Sources de temps

```powershell
# Debian en priorité, pool en secours (0x8 = mode client normal, sans rafale)
w32tm /config /manualpeerlist:"10.0.3.10,0x8 ie.pool.ntp.org,0x8" /syncfromflags:manual /reliable:yes /update
```

### Activer le serveur NTP

```powershell
# Sans ça, Windows ne répond pas aux requêtes des clients
Set-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Services\W32Time\TimeProviders\NtpServer" -Name Enabled -Value 1

# AnnounceFlags = 5 (1 + 4) :
#   1 = toujours annoncé comme serveur de temps, même sans être synchronisé
#   4 = annoncé comme source de temps fiable
Set-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Services\W32Time\Config" -Name AnnounceFlags -Value 5
```

### Pare-feu (obligatoire)

Sans cette règle, Windows reçoit les requêtes des clients mais ne répond pas.

```powershell
New-NetFirewallRule -DisplayName "NTP Server UDP 123" -Direction Inbound -Protocol UDP -LocalPort 123 -Action Allow -Profile Any -RemoteAddress 10.0.0.0/16
```

### Démarrage automatique et application

```powershell
Set-Service w32time -StartupType Automatic
Restart-Service w32time
w32tm /resync
```

### Autoriser le ping (optionnel, pour les tests)
```
Enable-NetFirewallRule -DisplayName "File and Printer Sharing (Echo Request - ICMPv4-In)"
```
Le ping (ICMP) n'est pas lié au NTP : la règle UDP 123 reste nécessaire.


## 2. Vérifications

```powershell
w32tm /query /source          # doit afficher 10.0.3.10
w32tm /query /status          # dernière synchro réussie récente
w32tm /query /peers           # liste des sources
w32tm /query /configuration | findstr /i "Enabled AnnounceFlags"
```

Vérifier que la règle pare-feu existe :

```powershell
Get-NetFirewallRule -DisplayName "NTP Server UDP 123" | Select DisplayName,Enabled,Profile
```

## 3. Couper et remettre le service

Utile pour simuler une panne de Windows lors d'un test de failover.

```powershell
Stop-Service w32time        # couper
Start-Service w32time       # remettre
Get-Service w32time         # état
w32tm /resync               # resynchroniser après le redémarrage
```

## 4. Logs et suivi en direct

### Capture du trafic NTP (UDP 123) en direct

```powershell
pktmon filter remove
pktmon filter add -p 123 -t UDP
pktmon start --capture --pkt-size 0 --comp nics -m real-time
# Ctrl+C puis :
pktmon stop
```
### Lire la capture

Exemple de ce qu'on doit voir quand tout fonctionne :

```
Direction Rx : 10.0.x.x.55585 > IP_WINDOWS.123   (requête d'Ubuntu)
Direction Tx : IP_WINDOWS.123 > 10.0.x.x.55585   (réponse de Windows)
```

- `Rx` seul, sans `Tx` après : Windows ne répond pas.
- Des paquets vers une IP du pool avec port source 123 : c'est la synchro normale de Windows.


### Log détaillé de W32Time

```powershell
w32tm /debug /enable /file:C:\Windows\Temp\w32time.log /size:10000000 /entries:0-300
Get-Content C:\Windows\Temp\w32time.log -Wait -Tail 20
```

Désactiver ensuite :

```powershell
w32tm /debug /disable
```

### Événements Windows

Observateur d'événements, Journaux Windows, Système, source `Time-Service`. En PowerShell :

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Microsoft-Windows-Time-Service'} -MaxEvents 20
```

### Historique des changements de source

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Microsoft-Windows-Time-Service'} -MaxEvents 20 | Format-Table TimeCreated, Id, Message -Wrap
```

## 5. Commandes utiles

| But | Commande |
|---|---|
| Source actuelle | `w32tm /query /source` |
| État de la synchro | `w32tm /query /status` |
| Liste des sources | `w32tm /query /peers` |
| Configuration | `w32tm /query /configuration` |
| Forcer une synchro | `w32tm /resync` |
| Couper le service | `Stop-Service w32time` |
| Remettre le service | `Start-Service w32time` |
| Redémarrer le service | `Restart-Service w32time` |
| État du service | `Get-Service w32time` |
| Règle pare-feu NTP | `Get-NetFirewallRule -DisplayName "NTP Server UDP 123" | Select DisplayName,Enabled,Direction,Action,Profile` |
| Pour voir les IP autorisées |`Get-NetFirewallRule -DisplayName "NTP Server UDP 123" | Get-NetFirewallAddressFilter | Select RemoteAddress` |
| Voir port autorisé | `Get-NetFirewallRule -DisplayName "NTP Server UDP 123" | Get-NetFirewallPortFilter | Select Protocol,LocalPort` |
| Timezone | `Get-TimeZone` |


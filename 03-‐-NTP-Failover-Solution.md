# NTP sur Windows Server (serveur de secours)

Windows Server se synchronise sur Debian (`10.0.3.10`) et sert aussi l'heure aux clients (Ubuntu) en secours. Si Debian tombe, Windows se rabat sur `ch.pool.ntp.org` et continue de servir l'heure.


## 1. Configuration manuelle

PowerShell en administrateur.

### Sources de temps

```powershell
# Debian en priorité, pool en secours (0x8 = mode client normal, sans rafale)
w32tm /config /manualpeerlist:"10.0.3.10,0x8 ch.pool.ntp.org,0x8" /syncfromflags:manual /reliable:yes /update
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

### Interrogation plus fréquente (optionnel)

300 s au lieu de 3600 s par défaut. Ne pas descendre plus bas sur le pool public.

```powershell
Set-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Services\W32Time\TimeProviders\NtpClient" -Name SpecialPollInterval -Value 300
```

### Démarrage automatique et application

```powershell
Set-Service w32time -StartupType Automatic
Restart-Service w32time
w32tm /resync
```

### Autoriser le ping (optionnel, pour les tests)

```powershell
# Windows en français
Enable-NetFirewallRule -DisplayName "Partage de fichiers et d'imprimantes (Demande d'écho - Trafic entrant ICMPv4)"

# Windows en anglais
Enable-NetFirewallRule -DisplayName "File and Printer Sharing (Echo Request - ICMPv4-In)"
```

Le ping (ICMP) n'est pas lié au NTP : la règle UDP 123 reste nécessaire.

### Changer l'IP de Debian sur une machine déjà configurée

```powershell
w32tm /config /manualpeerlist:"NOUVELLE_IP,0x8 ch.pool.ntp.org,0x8" /syncfromflags:manual /update
Restart-Service w32time
w32tm /resync
```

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

Tester que Windows répond, depuis un autre poste :

```powershell
w32tm /stripchart /computer:IP_WINDOWS /samples:3 /dataonly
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

### Événements Windows

Observateur d'événements, Journaux Windows, Système, source `Time-Service`. En PowerShell :

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Microsoft-Windows-Time-Service'} -MaxEvents 20
```

### Log détaillé de W32Time

```powershell
w32tm /debug /enable /file:C:\Windows\Temp\w32time.log /size:10000000 /entries:0-300
Get-Content C:\Windows\Temp\w32time.log -Wait -Tail 20
```

Désactiver ensuite :

```powershell
w32tm /debug /disable
```

### Capture du trafic NTP (UDP 123) en direct

```powershell
pktmon filter remove
pktmon filter add -p 123 -t UDP
pktmon start --capture --pkt-size 0 --comp nics -m real-time
# Ctrl+C puis :
pktmon stop
```

Pour filtrer sur un client, ajouter `-i IP_UBUNTU` à la commande `pktmon filter add`.

Avec Wireshark, filtre d'affichage : `udp.port == 123 && ip.addr == IP_UBUNTU`.

### Lire la capture

Exemple de ce qu'on doit voir quand tout fonctionne :

```
Direction Rx : 10.0.x.x.55585 > IP_WINDOWS.123   (requête d'Ubuntu)
Direction Tx : IP_WINDOWS.123 > 10.0.x.x.55585   (réponse de Windows)
```

- `Rx` seul, sans `Tx` après : Windows ne répond pas (voir dépannage).
- Des paquets vers une IP du pool avec port source 123 : c'est la synchro normale de Windows.

## 5. Dépannage

### Windows ne répond pas aux clients

Symptôme : dans pktmon, des `Rx` d'Ubuntu mais aucun `Tx` en retour.

À vérifier dans l'ordre :

1. **Règle pare-feu UDP 123 manquante** (cause la plus fréquente). pktmon capture avant le pare-feu, donc il voit le paquet arriver même s'il est ensuite bloqué.
   ```powershell
   Get-NetFirewallRule -DisplayName "NTP Server UDP 123" | Select DisplayName,Enabled,Profile
   ```
2. **Serveur NTP non activé** : `NtpServer` doit avoir `Enabled : 1` et `AnnounceFlags` doit valoir 5.
   ```powershell
   w32tm /query /configuration | findstr /i "Enabled AnnounceFlags"
   ```
3. **Windows non synchronisé** (source `Local CMOS Clock` ou stratum 0/16) : il refuse de servir l'heure.
   ```powershell
   w32tm /resync
   w32tm /query /status
   ```

### Le ping ne marche pas

Activer la règle ICMPv4 (section 2) pour le bon profil réseau :

```powershell
Get-NetConnectionProfile
```

Vérifier aussi que l'onglet Étendue de la règle n'est pas limité à un autre sous-réseau.

### Windows ne bascule pas sur le pool quand Debian tombe

W32Time interroge selon `SpecialPollInterval` (3600 s par défaut). Le réduire à 300 s (section 2) accélère la bascule.

## 6. Commandes utiles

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

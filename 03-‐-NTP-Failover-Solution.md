```powershell
w32tm /config /manualpeerlist:"10.229.38.170,0x8 ch.pool.ntp.org,0x8" /syncfromflags:manual /reliable:yes /update
Set-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Services\W32Time\TimeProviders\NtpServer" -Name Enabled -Value 1
Set-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Services\W32Time\Config" -Name AnnounceFlags -Value 5
Restart-Service w32time
w32tm /resync
```

Règle pare-feu UDP 123 entrant (sans elle, Windows ne répond pas aux clients) :

```powershell
New-NetFirewallRule -DisplayName "NTP Server UDP 123" -Direction Inbound -Protocol UDP -LocalPort 123 -Action Allow -Profile Any
```

Ping (optionnel, pour les tests) :

```powershell
Enable-NetFirewallRule -DisplayName "Partage de fichiers et d'imprimantes (Demande d'écho - Trafic entrant ICMPv4)"
```

Poll plus fréquent (optionnel, 5 min) :

```powershell
Set-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Services\W32Time\TimeProviders\NtpClient" -Name SpecialPollInterval -Value 300
Restart-Service w32time
```

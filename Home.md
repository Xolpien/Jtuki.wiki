# Järjestelmätuen ympäristö

Palvelimet on toteutettu virtualisoituna **VMWare**-alustalle. Sen rakenne on seuraava:


![JT verkko](https://user-images.githubusercontent.com/101387820/212892453-a50ad2e6-c04b-462a-90cd-351ae1ff1f0d.png)

## JTAD1

Järjestelmän ensimmäinen hakemistopalvelin on nimeltään _jtad1.sysmaintenance.intra_ ja sillä kiinteä ip-osoite `192.168.196.10`.

Laiteasetukset ilmenevät seuraavasta taulukosta:

| Asetus | Arvo |
|---|---|
Keskusmuisti | 4GB
Ytimet | 4
Levytila | 60GB
Verkkokortti | Host-only (VMNet2)

Käyttöjärjestelmänä on _Windows Server 2022 Standard_

| Asetus | Arvo |
|---|---|
Device name | JTAD1
Processor | Intel (R) Core (TM) i5-9500 @ 3.00GHz 3.00GHz (4 processors)
Installed RAM | 4,00 GB
Device ID | 
Product ID | 
System type | 64-bit operating system, x64-based processor

### Asennetut roolit

Kone on metsän ensimmäinen kontrolleri. Siinä on seuraavat roolit:

1. Active Directory Domain Services
2. Domain Name Services

ADDS:n asetukset ovat seuraavat

```powershell

#
# Windows PowerShell script for AD DS Deployment
#

Import-Module ADDSDeployment
Install-ADDSForest `
-CreateDnsDelegation:$false `
-DatabasePath "C:\Windows\NTDS" `
-DomainMode "WinThreshold" `
-DomainName "systemmaintenance.intra" `
-DomainNetbiosName "SYSTEMMAINTENAN" `
-ForestMode "WinThreshold" `
-InstallDns:$true `
-LogPath "C:\Windows\NTDS" `
-NoRebootOnCompletion:$false `
-SysvolPath "C:\Windows\SYSVOL" `
-Force:$true
```


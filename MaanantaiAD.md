# Käyttöjärjestelmä
Käyttöjärjestelmänä on Windows 2019 Server 64 bit ja siihen asennittiin graafinen käyttöliittymä. Maa-asetukset Finnish ja näppäimistö Finland.

## Verkko-asetukset

| Asetus | Arvo |
|---|---|
Konenimi (host) | MaanantaiAD
Toimialue (domain) | maanantai.intra
NetBIOS-toimialue | MAANANTAI
IP-osoite | 192.168.196.70 /24
Reititin (default gateaway) | 192.168.196.2
Ensisijainen DNS-palvelin | 127.0.0.1

# Palvelinroolit
Palvelimeen asennettiin seuraavat roolit:
* Active Directrory Services (ADDS)
* DNS Server

Roolien asennuksen yhteydessä lisättiin niihin liittyvät hallintatyökalut

Roolien lisäysasetukset on määritelty seuraavassa XML-tiedostossa

[ADrooli.xml](https://github.com/TimoKuukka/Testirepo/blob/main/ADasetukset.xml)

AD:n asetukset ilmenevät seuraavasta skriptistä, jolla voidaan suorittaa konfigurointi uudelleen:

``` powershell 
#
# Windows PowerShell script for AD DS Deployment
#

Import-Module ADDSDeployment
Install-ADDSForest `
-CreateDnsDelegation:$false `
-DatabasePath "C:\Windows\NTDS" `
-DomainMode "WinThreshold" `
-DomainName "maanantai.intra" `
-DomainNetbiosName "MAANANTAI" `
-ForestMode "WinThreshold" `
-InstallDns:$true `
-LogPath "C:\Windows\NTDS" `
-NoRebootOnCompletion:$false `
-SysvolPath "C:\Windows\SYSVOL" `
-Force:$true
```

## DNS-Palvelin
AD:n asennus lisää automaattisesti DNS-roolin ja tekee tarvittavat vyöhykkeet (zone) ja auktorisoi DNS-palvelimen AD-palveluun.
DNS forwarders-palvelimet määritellään käsin. WMWare-ympäristössä esimmäinen Forwarder-palvelin on WMWaren DNS-Palvelin.`192.168.196.2`


# Windows työasema
Tietokoneeseen luotu uusi virtuaalikone hakemistoon `/virtual/W10Maanantai`. Käyttöjärjestelmä on Windows 10 1021H2 64 bit suomenkielisenä.

## Virtuaalikoneen ohjelmistot
Koneeseen asennetut ohjelmat ilmenevät seuraavasta taulukosta:

| Sovellus | Versio | Asennushakemisto |
|---|---|---|
Draw.io desktop | 16.5.1 | `C:\Program Files\draw.io`
ShareX | 13.7.0 | `C:\Program Files\ShareX`
WireShark | 3.6.2 | `C:\Program Files\Wireshark`
Github desktop | 2.9.11 | `C:\Users\TimoK\AppData\Local\GitHubDesktop`
Office 2016 | 16.0 | `C:\Program Files\Microsoft Office`

### Microsoft Office asetukset
Koneeseen asennettiin seuraavat Office-ohjelmat.

 ![Officen asennusvalinnat](https://github.com/TimoKuukka/Testirepo/blob/main/docs/pictures/OfficeValinnat.png) 

(1) Valitse asennnettavat sovellukset "Suorita kaikki paikallisena". <br>
(2) Valintojen jälkeen painetaan `Asenna`-painiketta. 

### GitHub Desktop
Sovelluksella hallitaan paikallisia ja etärepositorion versiopäivityksiä. Sovelluksen käyttöliittymä näyttää seuraavalta:

 ![GiftHub ohjelman käyttöliittymä](https://github.com/TimoKuukka/Testirepo/blob/main/docs/pictures/GitHubDesktop.png) 

(1) Luettelo muuttuneista tiedostoista. <br>
(2) Painike, jolla muuttuneeet tiedostot siirretään versionhallintaan. <br>
(3) Repositorin avaaminen resurssien hallinnassa. <br>
(4) Etärepositorion avaaminen. <br>
(5, 6) Etärepositorien päivitys. <br>
(7) Valikkoriviltä voi avata muita repositorioita ja tehdä tyypillisempiä muokkauksia. <br>

## Pääkäyttötyökalut 
Hakemisto-, DNS ja DHCP-palvelimen hallinta voidaan tehdä työasemasta käsin. Tämä edellyttää RSAT-sovelluksen asentamisen (Remote Server Administration Tools) Paketti on ladattavissa [Microsoft lataussivulta](https://www.microsoft.com/en-us/download/details.aspx?id=45520).
Työkalun käyttöönotto [täältä](https://docs.microsoft.com/en-us/troubleshoot/windows-server/system-management-components/remote-server-administration-tools#rsat-for-windows-10-version-1809-or-later-versions).

Tarvittavat hakusanat:

* Remote -> AD-työkalut
* DNS
* DHCP

![image](https://user-images.githubusercontent.com/101090056/160381267-d02c235f-b163-46b4-a6a3-84fd4b2e07ec.png)

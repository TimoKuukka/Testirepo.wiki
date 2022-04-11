# NAT-verkko
Oletuksena uudet virtuaalikoneet käyttävät NAT-verkkoa. Koulussa kaikissa koneissa NAT-verkon osoitesarjana on 192.168.196.0/24 verkko.
Nat-verkon koneet liikennöivät Internettiin käyttämällä oikean koneen IP-osoitetta.



![WMWare NAT-verkko](https://github.com/TimoKuukka/Testirepo/blob/main/docs/pictures/VMWareNatVerkko.png)

# NAT-verkko ilman WMWare DHCP-palvelua
Koulussa on valmiiksi rakennettu verkko VMNet 9, jossa on NAT-palvelu, mutta ei DHCP-palvelinta, jolloin siihen voi rakentaa oman DHCP-palvelimen. Verkko käyttää osoitesarjaa `192.168.192.0/24`

![VMWare Net 9 verkko](https://github.com/TimoKuukka/Testirepo/blob/main/docs/pictures/VMNet9.png)

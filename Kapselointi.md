# Kapselointi
Tietoliikenteessä käytetään samanaikaisesti useita eri tiedonsiirtoon liittyviä sääntöjä ja menetelmiä, joita kutsutaan **protokolliksi**. MAC-osoitteet kuuluvat **Ethernet**-protokollaan, IP-osoitteet IP-protokollaan. Usein puhutaan protokollapinoista (protocol stack). Internet-liikenne perustuu TCP/IP-protokollapinoon. Pinossa on useita eri protokollia, jotka hoitavat vain niille kuuluvia tehtäviä ottamatta kantaa muiden protokollien tietoihin. Toinen tapa kuvata protokollien toimintaa on kuvata niitä sisäkkäisinä kapseleinta (encapsule). 

![TCPIPPino](https://github.com/user-attachments/assets/a9e5d25b-2e6f-46f6-911f-a8f920ba9c92)

Edellisessä kuvassa näkyy TCP/IP-protokollapinon rakenne. Ylin kerros on ns. sovelluskerros, jossa toimivat palvelinohjelmistojen protokollat, kuten web:n **http** (HyperText Transfer Protocol) ja **https** (Secure HyperText Transfer Protocol). Tukihenkilö ei joudu ottamaan kantaa näiden protokollien toimintaa muuten kuin palomuurisääntöjen yhteydessä.

Kuljetuskerroksella toimii kaksi protokollaa: **TCP (Transmission Control Protocol)** ja **UDP (User Datagram Protocol)**. Niiden tehtävänä on pilkkoa asiakkaan ja palvelimen välinen datavirta järkevän kokoisiin tiedonsiirtoyksiköihin (protocol data unit) eli ns. paketteihin (packet).

TCP on tarkoitettu suurempien ja luotettavuutta vaativien datasiirto-operaatioiden suorittamiseen. UDP taas on suunniteltu lyhyiden viestien lähettämiseen.

Internet-kerros huolehtii reitityksestä IP-osoitteiden verkko-osan perusteella. **ICMP (Internet Control Message Protocol)** mahdollistaa verkon aktiivilaitteiden ja tarvittaessa tietokoneiden asetusten muuttamisen tai muutoksista ilmoittamisen. **PING-sovellus (Packet Internet Gropher) käyttää ICMP-protokollaa. **IGMP (Internet Group Management Protocol)** mahdollistaa ryhmäosoitteiden ylläpidon (D-luokan osoitteet). **GRE (Generic Routing Encapsulation) mahdollistaa erilaisten VPN-ratkaisujen (Virtual Private Network) toiminnan.

Liityntäkerroksen Ethernet-protokolla tarjoaa fyysiset MAC-osoitteet lähiverkkokäyttöön ja sen avulla varmistetaan, että vastaanotetut datapaketit ovat ehjiä.

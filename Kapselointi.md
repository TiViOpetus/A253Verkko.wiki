# Kapselointi
Tietoliikenteessä käytetään samanaikaisesti useita eri tiedonsiirtoon liittyviä sääntöjä ja menetelmiä, joita kutsutaan **protokolliksi**. MAC-osoitteet kuuluvat **Ethernet**-protokollaan, IP-osoitteet IP-protokollaan. Usein puhutaan protokollapinoista (protocol stack). Internet-liikenne perustuu TCP/IP-protokollapinoon. Pinossa on useita eri protokollia, jotka hoitavat vain niille kuuluvia tehtäviä ottamatta kantaa muiden protokollien tietoihin. Toinen tapa kuvata protokollien toimintaa on kuvata niitä sisäkkäisinä kapseleinta (encapsule). 

![TCPIPPino](https://github.com/user-attachments/assets/a9e5d25b-2e6f-46f6-911f-a8f920ba9c92)

Edellisessä kuvassa näkyy TCP/IP-protokollapinon rakenne. Ylin kerros on ns. sovelluskerros, jossa toimivat palvelinohjelmistojen protokollat, kuten web:n **http** (HyperText Transfer Protocol) ja **https** (Secure HyperText Transfer Protocol). Tukihenkilö ei joudu ottamaan kantaa näiden protokollien toimintaa muuten kuin palomuurisääntöjen yhteydessä.

Kuljetuskerroksella toimii kaksi protokollaa: **TCP (Transmission Control Protocol)** ja **UDP (User Datagram Protocol)**. Niiden tehtävänä on pilkkoa asiakkaan ja palvelimen välinen datavirta järkevän kokoisiin tiedonsiirtoyksiköihin (protocol data unit) eli ns. paketteihin (packet). Kuljetuskerroksen tiedoista tärkein on porttinumero (port number), joka kertoo paketia lähettävän ja vastaanottavan ohjelman.

TCP on tarkoitettu suurempien ja luotettavuutta vaativien datasiirto-operaatioiden suorittamiseen. UDP taas on suunniteltu lyhyiden viestien lähettämiseen.

Internet-kerros huolehtii reitityksestä IP-osoitteiden verkko-osan perusteella. **ICMP (Internet Control Message Protocol)** mahdollistaa verkon aktiivilaitteiden ja tarvittaessa tietokoneiden asetusten muuttamisen tai muutoksista ilmoittamisen. **PING-sovellus (Packet Internet Gropher) käyttää ICMP-protokollaa. **IGMP (Internet Group Management Protocol)** mahdollistaa ryhmäosoitteiden ylläpidon (D-luokan osoitteet). **GRE (Generic Routing Encapsulation) mahdollistaa erilaisten VPN-ratkaisujen (Virtual Private Network) toiminnan.

Kuljetuskerroksen porttinumero ja IP-osoite muodostavat yhdessä ns. **soketin (socket)**, joka yksilöi asiakkaan ja palvelimen välisen yhteyden.

Liityntäkerroksen Ethernet-protokolla tarjoaa fyysiset MAC-osoitteet lähiverkkokäyttöön ja sen avulla varmistetaan, että vastaanotetut datapaketit ovat ehjiä.

![Kapselointi2](https://github.com/user-attachments/assets/906d4a67-64df-4ddb-973a-dfc3dff0265e)

Kuvassa näkyy kapseloinnin periaate. Ehthernet-kehys kuljettaa sisällään IP-pakettia, jonka sisällä on TCP-paketti, jonka sisällä taas sovelluksen protokolla, esim http tai https. Jokainen kerros lisää dataan omat **otsakkeensa (header)** TCP porttinumeron, IP IP-osoitteen ja verkkokortti MAC-osoitteen. Terminä kapselointi tarkoittaa sitä, että verkkokortti tutkii vain MAC-osoitteita, eikä ota kantaa IP-osoitteeseen tai porttinumeroihin. Tietokoneen tai aktiivilaitteen reititys tutkii vain IP-osoitteita jne.

## Porttinumerot ja socketit
Soketti (socket) tarkoittaa sananmukaisesti pistotulppaa. Töpselissä on kaksi nastaa. Samoin tietoliiknneyhteys muodostuu kahden tiedon IP-osoitteen ja porttinumeron perusteella. Palvelinsovelluksilla on aina tietty kiinteä porttinumeo. Esim. Web-sovellusten http:n porttinumero on 80, SQL Serverin 1433. Asiakasohjelma, kuten selain käyttää dynaamisia porttinumeroita, eli jotain vapaata numeroa, joka ei ole käytössä. Kun selain muodostaa yhteyden web-palvelimeen sen IP-osoitteen ja TCP-porttinumeron `80`perusteella. Samalla se ilmoittaa oman IP-osoitteensa IP-datagrammissa ja sen portin numeron, johon haluaa ladatun sivun TCP-segmentin lähettäjän porttinumeron avulla.

Porttinumeroita voi tarkastella komennolla `netstat`. Se kertoo, mitä soketteja on käytössä. Palvelimen portit eli ns. kuuntelevat portit voi selvittää komennolla `netstat -a`

```shell
  TCP    0.0.0.0:49666          a253-00:0              LISTENING
  TCP    0.0.0.0:49669          a253-00:0              LISTENING
  TCP    0.0.0.0:49676          a253-00:0              LISTENING
  TCP    0.0.0.0:49677          a253-00:0              LISTENING
  TCP    0.0.0.0:49678          a253-00:0              LISTENING
  TCP    0.0.0.0:49702          a253-00:0              LISTENING
  TCP    0.0.0.0:50073          a253-00:0              LISTENING
  TCP    127.0.0.1:49706        a253-00:49707          ESTABLISHED
  TCP    127.0.0.1:49707        a253-00:49706          ESTABLISHED
  TCP    127.0.0.1:56974        a253-00:0              LISTENING
  TCP    172.30.80.1:139        a253-00:0              LISTENING
  TCP    192.168.253.100:139    a253-00:0              LISTENING
  TCP    192.168.253.100:7680   A251-10:63735          TIME_WAIT
  TCP    192.168.253.100:7680   A251-16:63797          TIME_WAIT
  TCP    192.168.253.100:7680   A253-07:63272          TIME_WAIT
```
Jos tilana on `ESTABLISHED` koneesta on aktiivinen yhteys toiseen koneeseen. `TIME_WAIT`-tila kertoo, että yhteyttä ollaan lopettamassa, mutta odotetaan vielä mahdollisesti puuttuvia paketteja. `CLOSE_WAIT`-tilassa on yhteyden aloittaja on ilmoittanut katkaisevansa yhteyden, mutta odottaa toisen pään ilmoittavan myös yhteyden katkaisemisesta. `LISTENING` kertoo, että koneessa on palvelinsovellus, joka käyttää porttia ja ottaa vastaan yhteyksiä ulkopuolelta.

![Soketit](https://github.com/user-attachments/assets/d0dc1176-b670-494e-b688-0b47535ef11d)

Työaseman täytyy tietää palvelimen IP-osoite ja palvelinohjelman käyttämä kuljetusprotokolla (TCP tai UDP) sekä porttinumero. Ensimmäisen viestin yhteydessä palvelin saa tietää, mihin porttiin ja IP-osoitteeseen työasemalle vastataan (return socket). Työaseman porttinumerot ovat **dynaamisia**, joka tarkoittaa sitä, että portiksi valitaan jokin yli 1024 oleva portti, joka ei ole muussa käytössä silä hetkellä. Käytännössä numerot ovat Windows-koneissa yli 10 000. Soketit esitetään usein muodossa _IP-osoite_`:`_porttinumero_.

# Osoitteenkääntöpalvelu
Edellisessä kuvassa työasemat käyttävät intranet-osoitteita, joista ei voi todellisuudessa käydä suoraan internet-liikenettä. Työaseman IP-osoite pitää vaihtaa julkiseksi IP-osoitteeksi ennen reititystä internettiin. IPv4-toteutuksissa tämä tehdään yleensä reitittimeen asennetun NAT-palvelimen (Network Address Translation) avulla. Alkuperäinen NAT toimii siten, että organisaatiolla on esim. 100 kpl julkisia IP-osoitteita, jotka annetaan koneille silloin, kun ne liikennöivät internettiin. Nykyisin kuitenkin käytetään NAPT-palvelua (Network Address and Port Translation), jossa kaikki sisäverkon koneet käyttävät internet-liikenteessä reitittimen julkista IP-osoitetta ja muutettua porttinumeroa. Tästä saatetaan käyttää myös lyhennettä PAT (Port Address Translation). Arkikielessä terminä on yleensä pelkkä NAT.

![Natti](https://github.com/user-attachments/assets/f01ee101-6dd0-40f0-83c6-a1e19b690ab2)

Kuvassa NAPT-palvelu luo uudet soketit paluupaketteja varten. Niissä vastaanottajana on Reititin-NAPT-palvelimen julkinen IP-osoite ja jokainen yhteys saa uuden porttinumeron, esim 10 000 eteenpäin. Yhteyksien ylläpito perustuu yksinkertaiseen talukkoon:

| Alkuperäinen Lähettäjä | Alkuperäinen Vastaanottaja | Muutettu Lähettäjä (dynaaminen) | Muutettu Vastaanottaja |
|---|---|---|---|
192.168.253.100 : 32101 | 135.181.140.230 : 447 | 83.138.183.2 : 10001 | 135.181.140.230 : 447
192.168.253.150 : 12550 | 135.181.140.230 : 447 | 83.138.183.2 : 10002 | 135.181.140.230 : 447

Taulukossa ei todellisuudessa muuteta vastaanottajan sokettia. Protokolla mahdollistaa kuitenkin myös sen muuttamisen, jolloin lähettäjän IP-osoitteet ja portit voidaan piilottaa käyttäjiltä. Tätä ominaisuutta ei juurikaan nykyaikana enää käytetä. Tämä on esimerkki ns. dynaamisesta osoitteen käännöstä, jolla mahdollistetaan asikkaiden (työasemien) käyttäminen yksityisistä (intranet) osoitteista. Tarvittaessa voidaan myös tehdä ns. staattinen osoitteenkääntö, jossa palvelin on sisäverkossa ja käyttää intranet-osoitetta. Staattisesta osoitteenkäännöstä käytetään myös termiä port forwarding.

| Alkuperäinen Lähettäjä | Alkuperäinen Vastaanottaja | Muutettu Lähettäjä | Muutettu Vastaanottaja (staattinen) |
|---|---|---|---|
0.0.0.0 : 0 | 83.138.183.2 : 80 | 0.0.0.0 : 0 | 192.168.253.10 : 8080 
0.0.0.0 : 0 | 83.138.183.2 : 447 | 0.0.0.0 : 0 | 192.168.253.10 : 447 

Edellisessä esimerkissä sisäverkon koneeseen `192.168.253.10` on asennettu web-palvelin, joka käyttää http-porttina TCP-porttia `8080` ja https-porttina vakioporttia `447`. Merkintä `0.0.0.0` tarkoittaa mitä tahansa IP-osoitetta. Samoin portti `0` tarkoittaa mitä tahansa porttia. Merkintä `255.255.255.255` taas tarkoittaa kaikkia IP-osoitteita. Lisäksi on hyvä muistaa, että koko A-luokan osoitesarja `127.0.0.0/8` on tarkoitettu tietokoneen sisäiseen käyttöön, vaikka siitä käytetään vain **loopback**-osoitetta `127.0.0.1`

> :warning: Sovellukset, jotka eivät käytä porttinumeroita eivät välttämättä toimi NAPT-järjestelmissä oikein. Esim. **PING** (Packet Internet Groper) käyttää ICMP-protokollaa, jossa ei ole kuljetuskerroksen protokollaa lainkaan. Ainoastaan IP-osoitetta voidaan käyttää. Jos NAPT-palvelimessa on vain yksi julkinen IP-sosoite, vain ensimmäinen pingaaja saa vastaukset (ICMP Echo Reply).
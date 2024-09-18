# Verkon vianhaku
Käyttöjärjestelmä tarjoaa verkon toiminnan selvittämiseen ja vianhakuun valmiit perustyökalut. Ne ovat pääosin komentopohjaisia.

| Ohjelma | Käyttötarkoitus |
|---|---|
PING (Packet Internet Groper) | Lähettää yhteyden testauspaketin kohdejärjestelmälle
NSLOOKUP | Lähettää kyselyitä DNS-palvelimille
NETSTAT | Selvittää yhteyksien tilan ja kuuntelussa olevat palvelinportit
IPCONFIG (Windows) IFCONFIG (Linux) | Koneen IP-asetukset ja MAC-osoitteet
TRACERT | Reitityksen selvittämiseen oman ja kohdejärjestelmän välillä
ROUTE | Oman koneen reititystaulun tutkiminen ja muokkaus
ARP | IP-MAC-osoiteparien selvittäminen

## PING
Työkalua käytetään testipakettien lähettämiseen. Kun yhteyttä halutaan testata, ohjelma lähettää ICMP Echo Request -viestinä testipaketin vastaanottajalle. Vastaanottaja läheettää (jos haluaa) paketin takaisin ICMP Echo Reply -viestinä. Komennolla voi selvittää nopeasti toimivatko IP-verkon peruspalvelut.

`ping www.raseko.fi` selvittää saadaanko DNS-palvelusta tieto koneen IP-osoitteesta. Jos saadaan IP-osoite, DNS-palvelin toimii. Tarvittaessa selvitetään, onko IP-osoite oikein käyttämällä NSLOOKUP-komentoa.
`ping 10.66.0.2`selvittää muodostuuko yhteys tiettyyn IP-osoitteeseen. Pääsääntönä palomuureissa on se, että palvelimet vastaavat ICMP Echo -viesteihin ja työasemat eivät.

`ping /?` näyttää komennon syntaksin ja käytettävissä olevat parametrit.

```
C:\Users\MikaVainio>ping /?

Usage: ping [-t] [-a] [-n count] [-l size] [-f] [-i TTL] [-v TOS]
            [-r count] [-s count] [[-j host-list] | [-k host-list]]
            [-w timeout] [-R] [-S srcaddr] [-c compartment] [-p]
            [-4] [-6] target_name

Options:
    -t             Ping the specified host until stopped.
                   To see statistics and continue - type Control-Break;
                   To stop - type Control-C.
    -a             Resolve addresses to hostnames.
    -n count       Number of echo requests to send.
    -l size        Send buffer size.
    -f             Set Don't Fragment flag in packet (IPv4-only).
    -i TTL         Time To Live.
```
Hakasulut `[ ]` tarkoittavat valinnaista (optional) parametria. 

## NSLOOKUP
Työkalu on tarkoitettu nimenselvitysongelmien hakemiseen. Komennolla on suora ja interaktiivinen tila.
`nslookup www.raseko.fi` selvittää oletusnimipalvelimelta, mitä IP-osoitteita kohdejärjestelmä käyttää.
`nslookup` käynnistää interaktiivisen tilan, jossa voi kysyä useamman koneen tietoja tai hakea muita kuin osoitetietueita DNS-palvelimelta. Interaktiivisesta tilasta poistutaan `exit`-komennolla.

Komennon ohjeen saa näkyville interaktiivisessa tilassa komennolla `help`. Ohjeen alku näyttää seuraavalta:

```
C:\Users\MikaVainio>nslookup
Default Server:  DC1.starasoft.intra
Address:  10.66.0.2

> help
Commands:   (identifiers are shown in uppercase, [] means optional)
NAME            - print info about the host/domain NAME using default server
NAME1 NAME2     - as above, but use NAME2 as server
help or ?       - print info on common commands
set OPTION      - set an option
    all                 - print options, current server and host
    [no]debug           - print debugging information
    [no]d2              - print exhaustive debugging information
    [no]defname         - append domain name to each query
    [no]recurse         - ask for recursive answer to query
    [no]search          - use domain search list
    [no]vc              - always use a virtual circuit
    domain=NAME         - set default domain name to NAME
    srchlist=N1[/N2/.../N6] - set domain to N1 and search list to N1,N2, etc.
    root=NAME           - set root server to NAME
    retry=X             - set number of retries to X
    timeout=X           - set initial time-out interval to X seconds

```
`nslookup www.raseko.fi 8.8.8.8` komennolla kysytään rasekon web-palvelimen tietoja Googlen DNS-palvelimelta `8.8.8.8`.

![DNSForward](https://github.com/user-attachments/assets/84638172-59db-44c6-bde3-c86a43c507e8)

Koneen asetuksissa on määritelty käytettävissä olevat DNS-palvelimet. Yleensä ne ovat AD-integroidut oman siväverkon /  DNS-palvelimet. Niiden tehtävänä on vastata oman organisaation koneita koskeviin kyselyihin. Jos kysytään ulkopuolisten (internetissä olevien) koneiden osoitteita, kysely ohjataan oman operaattorin DNS-palvelimille. Niiden välimuistista tieto löytyy suurella todennäköisyydellä. Jos tietoa ei saada kysytään osoitetta juuritason palvelimilta. 

## NETSTAT
Komennolla selvitetään, mitä yhteyksiä (soketteja) on käytössä. `-a`-parametria käyttämällä nähdään myös palvelinsovellusten yhteyksiä vastaanottavien (kuuntelevien) porttien numerot. Komennon ohje näyttää seuraavalta

```
C:\Users\MikaVainio>netstat /?

Displays protocol statistics and current TCP/IP network connections.

NETSTAT [-a] [-b] [-e] [-f] [-i] [-n] [-o] [-p proto] [-r] [-s] [-t] [-x] [-y] [interval]

  -a            Displays all connections and listening ports.
  -b            Displays the executable involved in creating each connection or
                listening port. In some cases well-known executables host
                multiple independent components, and in these cases the
                sequence of components involved in creating the connection
                or listening port is displayed. In this case the executable
                name is in [] at the bottom, on top is the component it called,
                and so forth until TCP/IP was reached. Note that this option
                can be time-consuming and will fail unless you have sufficient
                permissions.
  -e            Displays Ethernet statistics. This may be combined with the -s
                option.
  -f            Displays Fully Qualified Domain Names (FQDN) for foreign
                addresses.
  -i            Displays the time spent by a TCP connection in its current state.
  -n            Displays addresses and port numbers in numerical form.
  -o            Displays the owning process ID associated with each connection.
  -p proto      Shows connections for the protocol specified by proto; proto
                may be any of: TCP, UDP, TCPv6, or UDPv6.  If used with the -s
                option to display per-protocol statistics, proto may be any of:
                IP, IPv6, ICMP, ICMPv6, TCP, TCPv6, UDP, or UDPv6.
  -q            Displays all connections, listening ports, and bound
                nonlistening TCP ports. Bound nonlistening ports may or may not
                be associated with an active connection.
  -r            Displays the routing table.
  -s            Displays per-protocol statistics.  By default, statistics are
                shown for IP, IPv6, ICMP, ICMPv6, TCP, TCPv6, UDP, and UDPv6;
                the -p option may be used to specify a subset of the default.
  -t            Displays the current connection offload state.
  -x            Displays NetworkDirect connections, listeners, and shared
                endpoints.
  -y            Displays the TCP connection template for all connections.
                Cannot be combined with the other options.
  interval      Redisplays selected statistics, pausing interval seconds
                between each display.  Press CTRL+C to stop redisplaying
                statistics.  If omitted, netstat will print the current
                configuration information once.
```
## IPCONFIG
Näyttää koneen käytössä olevat asetukset. Jos ne on saatu DHCP-palvelimelta, ne voidaan vaihtaa pääkäyttäjätilassa (run as administrator).

`ipconfig /all` näyttää kaikkien verkkokorttien asetukset, myös virtuaakorttien. `ipconfig /release` poistaa DHCP-palvelimelta saadut asetukset käytöstä. `ipconfig /renew` pyytää palvelimelta uudet asetukset.

## TRACERT
Selvittää kahden koneen välillä olevat reitittimet:

```
C:\Windows\System32>tracert www.raseko.fi

Tracing route to fi-rantala.seravo.com [135.181.132.118]
over a maximum of 30 hops:

  1    <1 ms    <1 ms    <1 ms  192.168.253.1
  2     2 ms     7 ms    <1 ms  192.168.66.1
  3     1 ms     2 ms     1 ms  62-183-143-129.co.dnainternet.fi [62.183.143.129]
  4     2 ms     2 ms     2 ms  inet-sr2x.o.dnaip.fi [62.78.106.251]
  5     4 ms     4 ms     4 ms  dna.ficix1.ficix.fi [193.110.226.20]
  6     4 ms     4 ms     4 ms  hetzner.ficix1.ficix.fi [193.110.226.44]
  7     5 ms     4 ms     4 ms  core31.hel1.hetzner.com [213.239.224.38]
  8     5 ms     5 ms     4 ms  ex9k2.dc4.hel1.hetzner.com [213.239.252.210]
``` 
Kuvasta nähdään, että ensimmäinen reititin on koneen oletusyhdyskäytävä (default gateway) `192.168.253.1`, josta liikeen menee edelleen Rasekon sisäverkon reitittimelle `192.168.66.1`. Seuraava IP-osoite on julkinen ja laitteella on myös nimi, joka kertoo sen kuuluvan DNA:lle. **FICIX** (Finnish Comercial Internet Exchange) on suomalaisten internetoperaattoreiden omistama yritys, joka huolehtii operaattoriverkkojen välisestä reitityksestä.

## ROUTE
Komennon avulla hallitaan Windows-koneen reititystä. Nykyinen reititystaulu saadaan näkyviin komennolla `route print`. Tulosteen alku on seuraava:

```
IPv4 Route Table
===========================================================================
Active Routes:
Network Destination        Netmask          Gateway       Interface  Metric
          0.0.0.0          0.0.0.0    192.168.253.1  192.168.253.100     25
        127.0.0.0        255.0.0.0         On-link         127.0.0.1    331
        127.0.0.1  255.255.255.255         On-link         127.0.0.1    331
```
Merkintä `0.0.0.0` tarkoittaa mitä tahansa verkkoa tai maskia, jota ei ole erikseen mainittu reititystaulussa. Sitä käytetään oletusreitin määrittelyyn. Oletusreitti johtaa aina lähimpään reitittimeen eli oletusyhdyskäytävään (default gateway) Gateway-sarakkeessa on sen IP-osoite `192.168.253.1`. Interface-sarakkeessa on sen verkkokortin IP-osoite, josta on yhteys ko. reitittimeen. Metric-sarake kertoo yhteyden suhteellisen nopeuden. `127.0.0.1`-osoitetta kone käyttää keskustellessan itsensä kanssa. `On-link`-merkintä tarkoittaa, ettei yhteyden muodostamiseen tarvita reititintä.

## ARP
`arp -a`-komennolla nähdään onko saatu vastaus MAC-osoitetta koskevaan kyselyyn. Jos oman lähiverkon IP-osoitetta vastaavaa MAC-osoitetta ei ole näkyvissä, syynä on yleensä se, että kone ei ole päällä tai fyysinen yhteys on poikki.

```
C:\Windows\System32>arp -a

Interface: 192.168.253.100 --- 0xa
  Internet Address      Physical Address      Type
  192.168.253.1         c8-cb-b8-de-6b-00     dynamic
  192.168.253.101       84-a9-3e-8c-21-1b     dynamic
  192.168.253.102       84-a9-3e-8c-24-89     dynamic
  192.168.253.103       84-a9-3e-8c-24-c1     dynamic
```
Ensimmäisellä rivillä on reitittimen `192.168.253.1` MAC-osoite. Tästä tiedetään, että yhteys on kunnossa. Muiden kuin oman verkon koneiden liikenteen kuuluu mennä tämän osoitteen kautta. Oman verkon koneiden MAC-osoitteiden pitää näkyä. 

> :warning: Windows-koneessa ARP-välimuisti tyhjennetään 4 min välein. Jos halutaan tutkia vastaako kone ARP-kyselyihin, kannattaa ensin tehdä PING-testi ja katsoa vasta sen jälkeen ARP-taulua.
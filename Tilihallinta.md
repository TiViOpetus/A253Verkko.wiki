# AGLP-sääntö
Suuremmissa organisaatioissa on paljon käyttäjiä, jolloin kannattaa miettiä, miten on järkevää jakaa käyttöoikeuksia. Käyttäjätilejä (user account) voidaan luoda sekä konekohtaisesti (local account) että organisaatiotasolla käyttäen hyväksi hakemistopalvelimia (directory server). Windows-maailmassa hakemistopalvelimina toimivat toimialueen hallintapalvelimet (Domain Controller), joissa on Active Directory-ohjelmisto (AD). **AGLP**-sääntö (Account to Global groups to Local groups then Permissions) on suositus siitä, miten käyttäjätunnukset ja ryhmät kannattaa luoda:

1. Luodaan käyttäjätunnus ja tehdään siihen liittyvät kirjautumisasetukset
2. Liitetään käyttäjätunnus AD:n käyttäjäryhmiin. Kaikki tunnukset kuuluvat `Domain Users`-ryhmään
3. Paikallisissa työasemiin ja palvelimiin luodaan käyttäjäryhmiä, joiden jäseniksi lisätään AD:ssa luotuja ryhmiä
4. Käyttöoikeudet annetaan paikallisille ryhmille.

## Tilien ja ryhmien hallinnan PS-skriptejä

Silloin, kun joudutaan tekemään suuri määrä muutoksia, kannattaa käyttää PowerShell skriptejä massaluontiin.

### Käyttäjien luonti CSV-tiedoston perusteella

```powershell
# LISÄTÄÄN UUSIA AD-KÄYTTÄJIÄ CSV-TIEDOSTOSTA
# ===========================================

# Tiedoston polku, josta käyttäjätiedot löytyvät
$Tiedosto = "C:\Users\Administrator\Documents\NewUsers.csv"

#  CSV = Comma Separated Values

# Muodostetaan lista lisättävistä käyttäjistä lukemalla tiedosto
$Käyttäjälista = Import-Csv -Delimiter ";" -Path $Tiedosto -Encoding Default
 

# Kryptataan ensimmäinen salasana
$Salasana = ConvertTo-SecureString -String "Q2werty7" -AsPlainText -Force

# Putkitetaan lista käyttäjienluontikomennolle
$Käyttäjälista | New-ADUser -AccountPassword $Salasana -ChangePasswordAtLogon 1 -Enabled 1
```
### Käyttäjätilien dokumentointi CSV-tiedostoon
```powershell
# Luetaan AD:n käyttäjätilit ja tallennetaan CSV-tiedostoksi
# ==========================================================

# Määritellään tiedoston nimi ja polku
$Tiedosto = "C:\Users\Administrator\Documents\KaikkiKäyttäjät2.csv"

# Luetaan AD:n tiedot ja tallennetaan ne tideostoon, välimerkiksi ; ja koodaus Unicode Exceliä varten
Get-ADUser -Filter * -Properties Description | Export-Csv -Path $Tiedosto -Delimiter ";" -Encoding Unicode
```
### Käyttäjien lisäämien ryhmään
```powershell
# LISÄÄ KÄYTTÄJÄT RYHMÄÄN CSV-TIEDOSTOSTA
# =======================================

# Tiedoston nimi ja polku
$Tiedosto = "C:\Users\Administrator\Documents\JohtoryhmanJasenet.csv"

# Ryhmän nimi
$Ryhmä = "Johto"

# Lista ryhmän jäsenistä
$Lista = Import-Csv -Path $Tiedosto -Delimiter ";" -Encoding Default

# Laskuri joka näyttää lisättyjen jäsenten määrän
$Laskuri = 0

# Lisätään listasta rivi ryhmän jäseneksi käyttämällä foreach-silmukkaa,
# koska Add-GroupMember ei tue putkitusta
foreach($Rivi in $Lista)
{
    Add-ADGroupMember -Identity $Ryhmä -Members $Rivi.SamAccountName
    $Laskuri = $Laskuri + 1
}

$Ilmoitus = "Ryhmään " + $Ryhmä + " lisättiin " + $Laskuri + " uutta jäsentä"

Write-Warning $Ilmoitus
```
> 💡 Esimerkkiskriptien **Excel**- ja CSV-tiedostot löytyvät Code-sivulta.
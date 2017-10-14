# Powershell pääkäyttäjän työvälineenä 

PowerShell on Windows-pohjaisten tietojärjestelmien pääkäyttäjille ja ylläpitäjille tarkoitettu komentoympäristö (shell). Se perustuu pieniin komentosovelmiin (commandlet) ja yksinkertaisiin perusohjelmointirakenteisiin. Sen tarkoituksena on mahdollistaa pienten ohjelmien (skriptien) rakentaminen Unix- ja Linux-järjestelmien shell skriptien tapaan. Siinä ei ole vakiintunutta komentokantaa, vaan käyttöjärjestelmän ja erilaisten sovellusten mukana tulevia moduleja käyttämällä päästään suorittamaan samoja toimintoja, kuin vastaavilla graafisen käyttöliittymän työkaluilla. 

## Komentosovelmat
Sovelmat muistuttavat Unix-komentoja. Niillä on yleensä useita parametrja, joiden nimen alussa on ``-`` merkki. Parametrien nimet ovat kuitenkin monikirjaimisia ja yleensä melko selkeästi ymmärrettäviä. Jatkossa komentosovelmasta käytetään yksinkertaisesti termiä komento.
```Powershell
Get-ADUser -filter *
```
Komennon alkuosa kertoo, mitä tehdään. Tavuviivan jälkeinen osa kertoo, mitä objektia käsitellään. Esimerkin komennolla haetaan (Get) hakemistopalvelimelta käyttäjäobjektin (ADUser) tiedot. Komennolle on annettu parametri ``-filter *``, jonka avulla on suodatettu tulosjoukkoon kaikki käyttäjät.

### Tavallisimmat komentojen alkuosat
* ``Get``  haetaan objektin tiedot
* ``Set``  muutetaan objektin ominaisuuksia
* ``New``  luodaan uusi objekti
* ``Remove``  poistetaan objekti
* ``Import``  tuodaan tietoja ulkoisesta lähteestä, esim. tiedostosta
* ``Export``  viedään tietoja ulkoiseen kohteeseen, esim. tiedostoon
* ``Out``  lähetetään tiedot näytettäväksi tai tallennettavaksi
* ``Write``  kaiutetaan tiedot halutussa muodossa, esim. näytölle
* ``Read``  luetaan syöte, esim. näppäimistöltä

### Komentosovelmat käsittelevät objekteja
Lähes kaikki komentosovelmat käsittelevät tai tuottavat objekteja (olioita). Niillä on ominaisuuksia (property) ja metodeja (method) samalla tavoin kuin nykyaikaisissa olio-ohjelmointikielissä. Uutta oliota luotaessa tai olemassaolevaa objektia muutettaessa ominaisuudet annetaan komennon parametreina. Muissa tilanteissa objektin ominaisuude selvitetään komennolla ``Get-Member``. Se listaa objektin ominaisuudet ja metodit.

## Putkittaminen
Valtaosa pääkäyttäjän tai ylläpitäjän tarvitsemista rutiineista voidaan hoitaa välittämällä komennon tulokset toisen komennon syötteeksi. Menetelmää kutsutaan putkittamiseksi (pipelining). Putkitus tehdään käyttämällä ``|`` merkkiä.

```Powershell
Get-ADUser -filter * | Get-Member
```
Komennon ``Get-ADUser -filter *`` tulokset (ADUser-objektit) lähetetään komennon ``Get-Member`` syötteeksi, jolloin saadaan selville objektien rakenne. Viimeisen komennon tulokset menevät oletuksena Powershell-komentoikkunaan. Tuloksia voi putkittaa edelleen uusille komennoille, esimerkiksi edellisen esimerkin tulokset graafisen käyttöliittymän taulukkoon:

```Powershell
Get-ADUser -filter * | Get-Member | Out-GridView
```
### Muuttujat
PowerShell käsittelee pääasiassa objekteja, jotka voivat sisältää eri tietotyyppeihin kuuluvia omimaisuuksia. Tästä syystä muuttujien tietotyyppejä ei yksinkertaisimmissa skripteissä tarvitse määritellä, vaan tietotyyppinä on oletuksena objekti. Koska skriptejä ei käännetä konekieliseksi ohjelmaksi, muistinvarauksesta ei tarvitse myöskään huolehtia tietotyyppejä määrittelemällä. Tarvittaessa tietotyyppi voidaan määritellä. Kaikki muuttujat alkavat ``$`` merkillä. Kun muuttujaa käytetään ensimmäisen kerran sille on annettava arvo sijoituslauseessa.

```Powershell
# Muuttujan arvona ADUser-objekti käyttäjästä Administrator
$PääKäyttäjä = Get-ADUser -Identity "Administrator"
# Muuttujan arvona ADUser-objektin Surname-ominaisuus Pääkäyttäjä-muuttujasta poimittuna 
$Sukunimi = $PääKäyttäjä.Surname 
# Muuttujan arvona vakioteksti, tietotyypiksi määritelty merkkijono (string)
[String]$Osoite = "Eeronkuja 3, 21200 RAISIO" 
```
Rakenteellisia tietotyyppejäkään ei tarvitse erikseen määritellä, vaan PowerShell-tulkki osaa rakentaa ne sijoituslauseen perusteella:
```Powershell
# Komento palauttaa monta ADUser-objektia muuttujaan --> vektori
$Käyttäjät = Get-ADUser -Filter *
# Annetaan muuttujalle useampi arvo --> vektori
$Palvelimet = "DC1", "DC2", "SQLServer1"
```
## Powershell tuo Unixin kaltaisen ympäristön Windows-maailmaan
Unix-laitteistoissa kaikki käyttöjärjestelmän komponentit ovat tiedostoja tai hakemistoja. Powershell pyrkii jäljittelemään tätä rakennetta. PowerShell Drive Providers näyttää mm. rekisterin, varmenteet ja ympäristömuutujat levyasemien kaltaisina rakenteina. Ne voidaan selvittää käyttämällä komentoa ``Get-PSDrive``.

Osaa Unix-komennoista voi myös käyttää, koska monille käyttöjärjestelmän perustoimintoja suorittaville komentosovelmille on tehty Unix-komennon mukaan nimetty **alias**. Esimerkiksi hakemistolistauksiin käytettävällä komentosovelmalla ``Get-ChildItem`` on alias ``ls`` vastaavan Unix-komennon mukaan nimettynä. Myös tärkeimmillä komentotulkin ja DOS-käyttöjärjestelmän komennoille on tehty vastaavat aliakset. ``DIR`` on toinen ``Get-ChildItem`` komentosovelman alias. Käyttäjä voi halutessaan luoda omia aliaksia kometosovelmille. Käytössä olevat aliakset voi selvittää ``Get-Alias`` komennolla.
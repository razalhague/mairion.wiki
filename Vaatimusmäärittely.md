# Vaatimusmäärittely

## Sisällysluettelo

* [Asiakastarina]()
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()


## Johdatus

Tämä dokumentti kuvailee alustavasti koodinimi "Mairion" tehtävien- ja ajanhallintasivuston vaatimusmäärittelyn.


### Palvelukuvaus

Mairionilla käyttäjä voi suunnitella ja hallita useita eri projekteja, asettaa tavoitteita eri kokoisille ajanjaksoille, seurata tehtäviin käytettyä aikaa, sekä katselmoida tuottavuuttaan.

Mairion ottaa paljon vaikutteita Scrumista, mutta soveltuu useiden rinnakkaisten projektien hallintaan.


### Tilaaja

Vaatimusmäärittely tehdään Ohjelmistosuunnittelu kurssille harjoitustyönä ja kuvaa JavaEE kurssille harjoitustyönä tehtävää järjestelmää.


### Toimittaja

Vaatimusmäärittelyn toteuttaa Ville Jokela.


## Asiakastarina

Asiakastarina kuvaa Viljamin ensimmäistä projektia, ja sisältää vain sivuston ilmaistilin ominaisuuksia.

Viljami kuulee Mairionin mainoksen podcastissa ja päättää kokeilla sitä. Podcastin antamasta linkistä Viljami ohjataan esittelysivulle, jossa mm. kerrotaan että perustili on ilmainen, joten Viljami päättää rekisteröityä sivustolle. Viljami ei halua syöttää kaikkia tietojaan järjestelmään käsin, joten hän rekisteröityy Google-tiliä käyttäen.

Viljami käy läpi lyhyen tutoriaalin sivuston perustoiminnoista (tehtävät, alatehtävät, ajan arviointi, ajanjaksot ja niiden suunnittelu).

Hän tekee uuden päätason tehtävän nimeltä "Valmistu koulusta". Hän merkitsee tämän suoritusajankohdaksi "tämä vuosikymmen". Hän ei osaa arvioida tämän tekemiseen kuluvaa aikaa, eikä usko tämän tehtävän tarvitsevan sen kummempaa kuvausta, joten hän jättää nämä kentätä toistaiseksi tyhjiksi. Päätason tehtävän alle hän tekee ala-tehtäviä "Läpäise JavaEE", "Läpäise Ohjelmistosuunnittelu", "Tee Oppari" jne. Hän antaa näille tehtäville myös vain nimet, ei muita tietoja.

Viljami aukaisee JavaEE-tehtävän päänäkymään, ja tekee tämän alle toistuvan tehtävän "Käy tunneilla", jonka hän asettaa toistumaan kerran viikossa (keskiviikkoisin), asettaa toiston aloitus- ja lopetuspäivämäärät, ja arvioi kestoksi seitsemän tuntia. Lisäksi hän tekee JavaEE-tehtävään ala-tehtävät ja lisää näille aika-arviot "Tee projektityö" (50 tuntia), "Tee viikkotehtävät" (15 tuntia) ja "Tee koe" (2 tuntia). Hän ei tällä hetkellä jaksa määritellä näitä tehtäviä tarkemmin, joten hän palaa takaisin "Valmistu koulusta" tehtävän näkymään. Koska hän määritteli kaikille JavaEE-tehtävän ala-tehtäville aika-arviot, järjestelmä pystyy laskemaan tälle tehtävälle aika-arvion automaattisesti. Hän merkitsee JavaEE-tehtävän suoritusajanjaksosi "tämä vuosi".

Seuraavana sunnuntaina kun hän kirjautuu sivustolle, järjestelmä pyytää häntä suunnittelemaan seuraavan viikon. Viljami avaa suunnittelunäkymän. Vasemmalla puolella on listattuna tehtäviä joiden suoritusajanjakso on yhteensopiva suunniteltavan viikon kanssa, kuten "Valmistu koulusta" ja "Läpäise JavaEE". Oikealla puolella on jo valmiina kyseisen viikon "Käy tunneilla" tehtävä. Viljami päättää ottaa projektityöstä vähän hommia tälle viikolle, joten hän painaa "Läpäise JavaEE" tehtävän laidassa olevaa kolmiota joka näyttää kyseisen tehtävän alatehtävät. Hän klikkaa projekti-tehtävän laidasta valikkoa, ja sieltä "osatavoite" valintaa. Popuppiin hän syöttää numeron 2 ja valitsee tavoitteen tyypiksi "ainakin näin paljon" ja painaa entteriä. Oikeanpuoleiseen listaan ilmestyy tehtävä "Osa Tee projektityöstä", jonka aika-arvio on 2 tuntia.

Viljamilla on muiden asioiden takia kiireinen viikko, joten hän painaa suunnittelunäkymästä OK:ta. Seuraavaksi järjestelmä pyytää häntä suunnittelemaan huomisen. Viljami siirtyy taas suunnittelunäkymään ja vetää vasemmanpuoleisesta listasta projektityön osa-tehtävän oikeanpuoleiseen listaan, joka asettaa tavoitteen tyypiksi "kunnes valmis". Hän painaa OK:ta.

Seuraavana aamuna Viljami kirjautuu taas järjestelmään, ja menee "tänään" näkymään. Tässä näkymässä on vain yksi tehtävä. Hän painaa tehtävän sivussa olevaa play nappia, joka aloittaa ajan seuraamisen tälle tehtävälle. Viljami käyttää n. kolme tuntia projektityön suunnitteluun, jonka aikana hän lisää projektityö-tehtävän alle monia alatehtäviä. Lopuksi hän palaa "tänään" näkymään ja painaa stop nappia, joka lopettaa ajan seuraamisen. Sivusto päästää tyydyttävän pling-äänen, ja selaimessa aukeaa popup ikkuna jossa on kaksi viestiä: "Olet saavuttanut tämän viikon tavoitteen 'Tee projektityö' tehtävälle!" ja "Olet tehnyt kaikki tämän päivän tehtävät!"

Keskiviikkona JavaEE-tuntien jälkeen Viljami hoksaa ettei muistanut suunnitella sen päivän tehtäviä, eikä aloittaa ajan seurausta tunneilla käynnille. Hän kirjautu järjestelmään ja aukaisee "tänään" näkymän. Hän klikkaa "Käy tunneilla" tehtävän valikkoa ja "syötä suoritusaika" valintaa. Popuppiin hän syöttää ajaksi 7 tuntia. Hän saa taas pling-äänen sekä viestit suoritetuista tehtävistä.

Kun Viljami vihdoin valmistuu, hän merkitsee "Valmistu koulusta" tehtävän merkatuksi. Koska tämä on ainoa päätason tehtävä, järjestelmä onnittelee Viljamia ja kysyy haluaako hän käyttää järjestelmää jonkin muun tehtävän seuraamiseen. Viljami valitsee "kyllä" vaihtoehdon ja syöttää uuden tehtävän nimeksi "Löydä töitä".


## Sidosryhmät ja profiilikuvaukset

Sivustolle on suunnitteilla kolmen tason käyttäjätilejä: perustoiminnot, tiimitoiminnot, ja organisaatiotoiminnot. Lisäksi perustilin omaava voi toimia tiimin tai organisaation jäsenenä, joten erilaisia käyttäjärooleja on yhteensä viisi. Perustili on tarkoitettu lähinnä yksityisasiakkaille ja yksityisille elinkeinonharjoittajille, tiimi-tili mikro- ja pienyrityksille sekä pienille yhteisöille, ja organisaatio-tili keskisuurille ja suurille yrityksille ja yhteisöille.

| Rooli | Nimi/Linkki | Kuvaus |
| :-: | :-: | :-: |
| perustili | [[Viljami]] |  |
| tiimi-tili | [[Elli]] |  |
| tiimin jäsen | [[Jorma]] |  |
| organisaatio-tili | [[Erkki]] |  |
| organisaation jäsen | [[Iida]] |  |
| Mairion ylläpitäjä | [[Armi]] |  |


## Sidosryhmäkuva (Stakeholder map)

Sivuston pääkäyttäjätyypit. Ei sisällä mitään ryhmiä jotka eivät suoraan käytä palvelua.

[[/actor map.png]]

## Asiakaspolku (Customer Journey)

Viljamin polku palvelun ensimmäisestä käyttökerrasta.

[[/new user - customer journey - Viljami.png]]

## Tärkeimmät käyttötapaukset

Diagrammi ei sisällä käyttäjätileihin liittyviä yleisiä käyttötapauksia kuten rekisteröityminen yms.

[[/use case diagram.png]]

| Käyttötapaus |
|:-:|
| [[Tehtävän lisäys]] |
| [[Tavoitteen asettaminen ajanjaksolle]] |

## Palveluun liittyvät toiminnalliset vaatimukset

| Vaatimus ID | Kuvaus | Tyyppi | Osa-alue | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|
|MRN0001| Palvelu täytyy toteuttaa Javalla | Tekninen | - | P1 |
|MRN0002| Tietojen tallennus ja haku tietokantaan/-kannasta täytyy toteutta JPA:lla | Tekninen | - | P1 |
|MRN0003| Käyttöliittymässä täytyy käyttää datasidonnaisia komponentteja | Tekninen | - | P1 |
|MRN0004| Käyttöliittymä täytyy olla MVC arkkitehtuurin mukainen | Tekninen | - | P1 |
|MRN0005| MVC arkkitehtuuri tulee toteutta Springillä | Tekninen | - | P1 |
|MRN0006| Kaikkien järjestelmässä käytettävän ulkoisen koodin lisenssien täytyy olla yhteensopivia AGPL 3.0:n kanssa | Tekninen | - | P1 |
|MRN0007| Järjestelmän täytyy automaattisesti laskea tehtävälle aika-arvio jos sen ala-tehtäville on manuaalisesti asetettu aika-arviot | toiminnallinen | tehtävienhallinta | P3 |
|MRN0008| Järjestelmän täytyy näyttää aikajakso-näkymässä siihen valittujen tehtävien eteneminen palkki-diagrammilla | toiminnallinen | tavoitteidenhallinta | P3 |
|MRN0009| Aikajaksoa suunnitellessa tehtävästä täytyy pystyä valitsemaan pala sillä aikajaksolla toteutettavaksi | toiminnallinen | tavoitteidenhallinta | P3 |
|MRN0010| Tehtävä täytyy pystyä merkitsemään käsitellyksi; joko tehdyksi, tai tekemättä jätetyksi | toiminnallinen | tavoitteidenhallinta | P3 |

  * Miten taulukoita luetaan: P1 = Erittäin tärkeä, P3 = Oleellinen, P5 = Triviaali


## Palveluun liittyvät ei-toiminnalliset vaatimukset

* järjestelmän tuottaman HTML koodin täytyy läpäistä W3C:n validaattori
* järjestelmässä olevan CSS koodin täytyy läpäistä W3C:n validaattori
* järjestelmän web-käyttöliittymä täytyy olla soveltuva automatisoituun testaukseen
* järjestelmän back-end täytyy olla kattavasti unit-testattu
* järjestelmän täytyy sisältää asetus joka helpottaa sen käyttöä värisokeille

### Suorituskyky

* järjestelmän vastaus-ajan täytyy pysyä alle puolen sekunnin 1000 yhtäaikaisen käyttäjän kuormalla
* järjestelmän täytyy pystä tallentamaan 100 000 käyttäjätiliä ja 100 000 000 tehtävää


### Tietoturva

* järjestelmä ei saa olla altis XSS haavoittuvuuksille
* järjestelmä ei saa olla altis XSRF haavoittuvuuksille


## Palvelu MockUp-prototyyppi

[Käyttöliittymän MockUp](https://ninjamock.com/s/2T4JL)


## Tärkeimmät tunnistetut ominaisuudet (Features)

  * Kirjataan tärkeimmät ominaisuudet
  * Mitä ovat oleelliset ominaiduudet ?
  * [Tsekkaa MVP - Minimum Viable Product Features](https://en.wikipedia.org/wiki/Minimum_viable_product)

| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 8](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 9](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


## Julkaisun suunnitelma


## Riskit  (Risks)

   * Tunnistetaan ohjelmistoon/palveluun liittyviä riskejä..
   * [Riskienhallinta](https://fi.wikipedia.org/wiki/Riskienhallinta)

| Vaatimus ID | Kuvaus | Tyyppi | Osa-alue | Vastuullinen | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|RISK001| Käyttäjämäärän äkillinen lisääntyminen, esim poikkeustilanteen aikana | - | P1 |
|RISK002| Palvelun käytettävyys heikkenee kovan kuormituksen aikana | Toiminnnallinen |  | P5 |
|RISK003| Heikon verkkoyhteyden vaikutus palvelun käyttöön | Toiminnnallinen | - | P3 |

  * Miten taulukoita luetaan: P1 = Erittäin tärkeä, P3 = Oleellinen, P5 = Triviaali

## Tuotteen yleiset vaatimukset


## Palvelun/ohjelmiston arkkitehtuuri

  * Tämä osio voidaan sisällyttää osaksi teknistä suunnittelua. 
  * Vaatimusmäärittelyssä voi kuitenkin olla  hyvä tarvittaessa kuvata yleistä totetutusta ja siihen liittyviä ongelmakohtia
  
![](https://camo.githubusercontent.com/5c169deb4debb278bb6219208f577843075ddab3/68747470733a2f2f7777772e64726f70626f782e636f6d2f732f6179707170797376726831316133312f636f6e747269626f6172642d6172636869746563747572652e706e673f646c3d31)

   * [Esimerkki elävästä elämästä](https://confluence.csc.fi/display/OPHPALV/Koodistopalvelun+tekninen+dokumentaatio)


### Sijoittelunäkymä (Deployment diagram)

  * Vaatimusmäärittelyssä tämä saattaa olla yksi hyödyllisimpiä UML-kuvauksia ?
  * Miten ohjelmisto/palvelu tulee karkeasti toimimaan osana vanhaa totetutusta..
  * Miten olemassa oleva järjestelmä tulee karkeasti toimimaan

![](https://www.lucidchart.com/publicSegments/view/6f727a36-f880-4dca-b5ac-133f6f860697/image.png)


## Riskiperustainen esi-testaussuunnitelma

### Tunnistetut riskit ja testikohtee

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve


##  Julkaisusuunnitelma ja priorisointi

Julkaisujärjestys ei aina ole lineaarinen. [Ks. Kriittinen polku](https://fi.wikipedia.org/wiki/Kriittinen_polku)
Joskus se saattaa tuntua siltä: [Release Plan](https://wiki.documentfoundation.org/ReleasePlan)


Toiminnallisuudet ja toteuttamisjärjestys

  * Ominaisuus 1 - Maaliskuu 2019
  * Ominaisuus 3 - Huhtikuu 2019
  * Ominaisuus 5 - Toukokuu 2019
  * Ominaisuus 2 - Syyskuu 2019

### Priorisointi 

  * Miten taulukoita luetaan: P1 = Erittäin tärkeä, P3 = Oleellinen, P5 = Triviaali

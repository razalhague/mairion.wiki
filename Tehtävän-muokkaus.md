## Tehtävän muokkaus

Käyttäjä muokkaa järjestelmässä jo olevan tehtävän tietoja.


## Kuva

![](https://raw.githubusercontent.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/master/images/Actor%20ja%20case.png)


### Meta-data

* Laatija: Ville Jokela
* Päiväys: 2017-04-07
* Versio: 1.0
* Prosessi: tehtävien hallinta
	
### Käyttäjäroolit

* peruskäyttäjä


### Esitiedot/ehdot	

* Käyttäjä on kirjautunut sisään.
* Käyttäjällä on esillä tehtävä jota hän haluaa muokata.


### Käyttötapauksen kuvaus

1. Käyttäjä avaa tehtävän muokkaus-tilassa. (P1) 
2. Käyttäjä muokkaa tehtävän tietoja.
3. Käyttäjä tallentaa muutokset.
4. Järjestelmä tarkistaa että kenttiin syötetyt arvot ovat niille asetetuissa rajoissa. (P2)
5. Järjestelmä tallentaa tehtävän uudet tiedot tietokantaan. (P3)
6. Järjestelmä avaa tehtävän taas katselu-tilassa.


### Poikkeukset
 
* P1: Käyttäjällä ei ole muokkaus-oikeuksia tehtävään. Järjestelmä ilmoittaa tästä käyttäjälle ja palaa tehtävän katselu-tilaan.
* P2: Kenttien tiedot eivät ole niille asetetuissa rajoissa. Järjestelmä ilmoittaa tästä käyttäjälle. Paluu tilaan 2.
* P3: Järjestelmä ei onnistu tallentamaan tietoja. Järjestelmä ilmoittaa tästä käyttäjälle. Paluu tilaan 2.


### Lopputulos	

Tehtävän uudet tiedot on tallennettu tietokantaan ja käyttäjä on tehtävän katselu-tilassa.


### Muut vaatimukset

1. Tehtävän avaaminen muutos-tilaan tai tallentaminen eivät saa normaalitilanteessa kestää yli puolta sekunttia.


### Käyttötiheys

Tehtävän muokkausta käytetään lähinnä uusia tehtäviä lisätessä. Normaalipäivänä käyttäjän oletetaan tekevan n. 2 muutosta, mutta suurempia kokonaisuuksia suunnitellessa tämä voi helposti kasvaa moneen kymmeneen samana päivänä.


### Muuta

Viestiyhteyskaavio:

[[/modify-task.png]]
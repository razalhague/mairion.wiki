## Tavoitteen asettaminen ajanjaksolle

Käyttäjä asettaa tehtävän tavoitteeksi ajanjaksolle.


## Kuva

![](https://raw.githubusercontent.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/master/images/Actor%20ja%20case.png)


### Meta-data

* Laatija: Ville Jokela
* Päiväys: 2017-04-07
* Versio: 1.0
* Prosessi: ajan hallinta
	
### Käyttäjäroolit

* peruskäyttäjä


### Esitiedot/ehdot	

* Käyttäjä on kirjautunut sisään.
* Käyttäjä on lisännyt tehtävän järjestelmään.
* Käyttäjä on ajanjakson suunnittelu-tilassa.


### Käyttötapauksen kuvaus

1. Käyttäjä valitsee haluamansa tehtävän.
2. Käyttäjä valitsee tavoitteen tyypin.
3. Käyttäjä syöttää tavoitteen mahdollisesti tarvimat lisätiedot.
4. Käyttäjä hyväksyy tavoitteen.
5. Järjestelmä tarkistaa että tavoitteen tarvitsemat lisätiedot ovat niille asetetuissa rajoissa. (P1)
5. Järjestelmä tallentaa tavoitteen tiedot tietokantaan. (P2)
6. Järjestelmä palaa ajanjakson suunnittelu-tilaan.


### Poikkeukset
 
* P1: Kenttien tiedot eivät ole niille asetetuissa rajoissa. Järjestelmä ilmoittaa tästä käyttäjälle. Paluu tilaan 3.
* P2: Järjestelmä ei onnistu tallentamaan tietoja. Järjestelmä ilmoittaa tästä käyttäjälle. Paluu tilaan 1.


### Lopputulos	

Tehtävän uudet tiedot on tallennettu tietokantaan ja käyttäjä on tehtävän katselu-tilassa.


### Muut vaatimukset

1. Tavoitteen tallennus ei saa normaalitilanteessa kestää yli puolta sekunttia.


### Käyttötiheys

Ominaisuutta oletetaan käytettävän normaalipäivänä n. 5 kertaa huomisen suunnitteluun, viikon viimeisenä päivänä n. 10 kertaa seuraavan viikon suunnitteluun, kuun viimeisenä päivänä n. 15 kertaa, vuoden neljänneksen viimeisenä päivänä n. 10 kertaa, ja vuoden viimeisenä päivänä n. 10 kertaa. Käyttökerrat tulevat kumulatiivisesti, joten vuoden viimeisenä päivänä odotetaan normaalikäyttäjän tekevän n. 50 tavoitteen asetusta.


### Muuta

Tavoitteen tyypit ja niiden tarvitsemat lisätiedot:

* valmiiksi: ei lisätietoja
   * Tavoite lasketaan onnistuneeksi jos tehtävä on merkattu tehdyksi ajanjakson loppuessa.
* vähintään: suunniteltu aikamäärä
   * Tavoite lasketaan onnistuneeksi jos tehtävää on tehty saman verran tai enemmän kuin suunniteltu aikamäärä, tai se on saatu valmiiksi.
* enintään: suunniteltu aikamäärä
   * Tavoite lasketaan onnistuneeksi jos tehtävää on tehty vähemmän kuin suunniteltu aikamäärä.
* mahdollisesti: ei lisätietoja
   * Tavoite lasketaan aina onnistuneeksi.
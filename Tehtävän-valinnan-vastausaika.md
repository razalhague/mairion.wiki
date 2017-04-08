### Tehtävän valinnan vastausaika

* ID : TCID0001
* Testitapauksen suunnittelija: Ville Jokela
* Testitapauksen hyväksyjä: -
* Luontipvm : 2017-04-08


### Päivityshistoria

* versio 1.0 - 2017-04-08 - Ville Jokela - testitapaus luotu


### Testin kuvaus

Tarkista että käyttäjä saa viestin tavoitteen asettamisen epäonnistumisesta tietokannan pettäessä.


### Testin tavoite

Tarkistetaan että järjestelmä pystyy toimimaan järkevästi yhden komponentin pettäessä.


### Linkit

  * Vaatimus: [[#1|Tehtävän valinta ajanjaksolle#ominaisuuteen-liittyvät-toiminnalliset-vaatimukset]] Tavoitteen tallennus ei saa normaalitilanteessa kestää yli puolta sekunttia.
  * Käyttötapaus: [[Tavoitteen asettaminen ajanjaksolle]]
  * Ominaisuus: [[Tehtävän valinta ajanjaksolle]]

### Alkutilanne (Pre-state): 

1. käyttäjä kirjautunut sisään
2. käyttäjä ajanjakson suunnittelu-tilassa
3. järjestelmässä on tehtävä joka voidaan valita ajanjaksolle
4. kuormitusgeneraattori päällä "normaalikuormitus" asetuksilla
5. yhteys testi-palveluun viiveetön


### Testiaskeleet (Test Steps)

| n | Testiaskel | Odotettu tulos |
| - | ---------- | -------------- |
| 1 | valitse tehtävä | tehtävä valittu |
| 2 | valitse tavoitteen tyypiksi "valmiiksi" | tyyppi valittu |
| 3 | tallenna tavoite |  |
| 4 | mittaa tallentamiseen kulunut aika | aika alle 0.5 sekuntia |


### Huomioitava testin aikana

N/A


### Testin lopputilanne (End-State)

valittu tehtävä on tallennettu tavoitteeksi valitulle ajanjaksolle


### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Tallentamiseen kului aikaa =< 0.5 sekuntia

FAIL Tallentamiseen kului aikaa > 0.5 sekuntia
### Tehtävän valinta usealle ajanjaksolle

* ID : TCID0005
* Testitapauksen suunnittelija: Ville Jokela
* Testitapauksen hyväksyjä: -
* Luontipvm : 2017-04-08


### Päivityshistoria

* versio 1.0 - 2017-04-08 - Ville Jokela - testitapaus luotu


### Testin kuvaus

Tarkista että tehtävä voidaan asettaa tavoitteeksi usealle eri ajanjaksolle.


### Testin tavoite

Tarkistetaan että käyttäjä pysyy ajantasalla tavoitteistaan.


### Linkit

  * Vaatimus: [[#1|Tehtävän valinta ajanjaksolle#ominaisuuteen liittyvät toiminnalliset vaatimukset]] Tehtävä täytyy pystyä valitsemaan tavoitteeksi usealle ajanjaksolle.
  * Käyttötapaus: [[Tavoitteen asettaminen ajanjaksolle]]
  * Ominaisuus: [[Tehtävän valinta ajanjaksolle]]


### Alkutilanne (Pre-state): 

1. käyttäjä kirjautunut sisään
2. järjestelmässä on tehtävä joka voidaan valita ajanjaksolle


### Testiaskeleet (Test Steps)

| n | Testiaskel | Odotettu tulos |
| - | ---------- | -------------- |
| 1 | siirry tämän viikon suunnittelu-tilaan | tilassa näkyy tehtävä valittavana ajanjaksolle |
| 2 | valitse tehtävä tavoitteeksi, tyypillä "valmiiksi" | tehtävä valittu |
| 3 | tallenna tavoite | tavoite tallennettu |
| 4 | siirry tämän päivän suunnittelu-tilaan | tilassa näkyy sama tehtävä valittavana ajanjaksolle |
| 5 | valitse tehtävä tavoitteeksi, tyypillä "valmiiksi" | tehtävä valittu |
| 6 | tallenna tavoite | tavoite tallennettu |


### Huomioitava testin aikana

N/A


### Testin lopputilanne (End-State)

Tehtävä on valittu tavoitteeksi sekä "tämä viikko", että "tämä päivä" ajanjaksoille.


### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Tehtävä on valittu tavoitteeksi sekä "tämä viikko", että "tämä päivä" ajanjaksoille.

FAIL Tehtävä ei ole valittu tavoitteeksi joko "tämä viikko", tai "tämä päivä" ajanjaksoille.
### Tehtävän tavoitteen epävalidit lisätiedot

* ID : TCID0003
* Testitapauksen suunnittelija: Ville Jokela
* Testitapauksen hyväksyjä: -
* Luontipvm : 2017-04-08


### Päivityshistoria

* versio 1.0 - 2017-04-08 - Ville Jokela - testitapaus luotu


### Testin kuvaus

Tarkista että käyttäjä saa viestin syötettyään epävalideja tietoja tavoitteeseen.


### Testin tavoite

Tarkistetaan että käyttäjä saa ilmoituksen puutteellisista tiedoista.


### Linkit

  * Vaatimus: [[P1|Tavoitteen asettaminen ajanjaksolle#poikkeukset]] Kenttien tiedot eivät ole niille asetetuissa rajoissa. Järjestelmä ilmoittaa tästä käyttäjälle.
  * Käyttötapaus: [[Tavoitteen asettaminen ajanjaksolle]]
  * Ominaisuus: [[Tehtävän valinta ajanjaksolle]]


### Alkutilanne (Pre-state): 

1. käyttäjä kirjautunut sisään
2. käyttäjä ajanjakson suunnittelu-tilassa
3. järjestelmässä on tehtävä joka voidaan valita ajanjaksolle


### Testiaskeleet (Test Steps)

| n | Testiaskel | Odotettu tulos |
| - | ---------- | -------------- |
| 1 | valitse tehtävä | tehtävä valittu |
| 2 | valitse tavoitteen tyypiksi "vähintään" | tyyppi valittu |
| 3 | aseta tavoitteen lisätietoihin ajaksi -1 tuntia |  |
| 4 | tallenna tavoite | järjestelmä kertoo että tavoite on virheellinen |
| 5 | valitse tavoitteen tyypiksi "enintään" | tyyppi valittu |
| 6 | aseta tavoitteen lisätietoihin ajaksi 0 tuntia |  |
| 7 | tallenna tavoite | järjestelmä kertoo että tavoite on virheellinen |


### Huomioitava testin aikana

N/A


### Testin lopputilanne (End-State)

valittu tehtävä ei ole tallennettu tavoitteeksi valitulle ajanjaksolle, käyttäjä saanut virheviestit


### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS käyttäjä sai virheviestin kummastakin tavoitteesta ja tehtävä ei ole asetettu tavoitteeksi ajanjaksolle

FAIL käyttäjä ei saanut virheviestiä ja/tai tehtävä asetettu tavoitteeksi ajanjaksolle
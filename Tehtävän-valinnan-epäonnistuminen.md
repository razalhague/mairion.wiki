### Tehtävän valinnan epäonnistuminen

* ID : TCID0002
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

  * Vaatimus: [[P2|Tavoitteen asettaminen ajanjaksolle#poikkeukset]] Järjestelmä ei onnistu tallentamaan tietoja. Järjestelmä ilmoittaa tästä käyttäjälle.
  * Käyttötapaus: [[Tavoitteen asettaminen ajanjaksolle]]
  * Ominaisuus: [[Tehtävän valinta ajanjaksolle]]


### Alkutilanne (Pre-state): 

1. käyttäjä kirjautunut sisään
2. käyttäjä ajanjakson suunnittelu-tilassa
3. järjestelmässä on tehtävä joka voidaan valita ajanjaksolle
4. järjestelmän yhteys tietokantaan katkaistavissa


### Testiaskeleet (Test Steps)

| n | Testiaskel | Odotettu tulos |
| - | ---------- | -------------- |
| 1 | valitse tehtävä | tehtävä valittu |
| 2 | valitse tavoitteen tyypiksi "valmiiksi" | tyyppi valittu |
| 3 | katkaise järjestelmän yhteys tietokantaan | yhteys katki |
| 4 | tallenna tavoite | järjestelmä kertoo että tallennus epäonnistui |


### Huomioitava testin aikana

N/A


### Testin lopputilanne (End-State)

valittu tehtävä ei ole tallennettu tavoitteeksi valitulle ajanjaksolle, käyttäjä saanut virheviestin


### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS käyttäjä sai virheviestin

FAIL käyttäjä ei saanut virheviestiä
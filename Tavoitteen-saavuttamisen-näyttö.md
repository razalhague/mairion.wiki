### Tavoitteen saavuttamisen näyttö

* ID : TCID0004
* Testitapauksen suunnittelija: Ville Jokela
* Testitapauksen hyväksyjä: -
* Luontipvm : 2017-04-08


### Päivityshistoria

* versio 1.0 - 2017-04-08 - Ville Jokela - testitapaus luotu


### Testin kuvaus

Tarkista että käyttäjä saa tiedon tavoitteen saavuttamisesta.


### Testin tavoite

Tarkistetaan että käyttäjä pysyy ajantasalla tavoitteistaan.


### Linkit

  * Vaatimus: [[#2|Tehtävän valinta ajanjaksolle#ominaisuuteen liittyvät toiminnalliset vaatimukset]] Kun tavoite on saavutettu, tämä täytyy näyttää käyttäjälle.
  * Käyttötapaus: [[Tavoitteen asettaminen ajanjaksolle]]
  * Ominaisuus: [[Tehtävän valinta ajanjaksolle]]


### Alkutilanne (Pre-state): 

1. käyttäjä kirjautunut sisään
2. järjestelmässä on neljä tehtävää joka voidaan valita ajanjaksolle
3. käyttäjä asettanut tehtävät tavoitteeksi ajanjaksolle
   * yhden tavoitteen tyyppi on "valmiiksi"
   * yhden tavoitteen tyyppi on "vähintään", tuntimääränä 1 tunti
   * yhden tavoitteen tyyppi on "enintään", tuntimääränä 1 tuntia
   * yhden tavoitteen tyyppi on "mahdollisesti"


### Testiaskeleet (Test Steps)

| n | Testiaskel | Odotettu tulos |
| - | ---------- | -------------- |
| 1 | valitse tehtävä jonka tavoite-tyyppi on "valmiiksi" | tehtävä valittu, tavoite ei saavutettu |
| 2 | merkitse tehtävä tehdyksi | tehtävän tavoite saavutettu |
| 3 | valitse tehtävä jonka tavoite-tyyppi on "vähintään" | tehtävä valittu, tavoite ei saavutettu |
| 4 | merkitse tehtävää työstetyksi 1 tunti | tehtävän tavoite saavutettu |
| 5 | valitse tehtävä jonka tavoite-tyyppi on "enintään" | tehtävä valittu, tavoite saavutettu |
| 6 | lisää tehtävää työstetyksi 1 tunti | tehtävän tavoite saavutettu |
| 7 | lisää tehtävää työstetyksi 1 tunti | tehtävän tavoite epäonnistunut |
| 8 | valitse tehtävä jonka tavoite-tyyppi on "mahdollisesti" | tehtävä valittu, tavoite saavutettu |
| 9 | merkitse tehtävää työstetyksi 1 tunti | tehtävän tavoite saavutettu |
| 10 | merkitse tehtävä tehdyksi | tehtävän tavoite saavutettu |


### Huomioitava testin aikana

Kiinnitä tarkkaa huomiota mitkä tehtävät on odotettu saavutetuksi, ja millä testiaskeleella.


### Testin lopputilanne (End-State)

Kaikki tavoitteet merkattu saavutetuksi, paitsi tehtävä jonka tavoite-tyyppinä on "enintään", joka on merkitty epäonnistuneeksi.


### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS järjestelmän havaittu tila vastasi odotettua tulosta jokaisella testiaskeleella

FAIL järjestelmän havaittu tila poikkesi odotetusta tuloksesta millään testiaskeleella
# Tehtävän valinta ajanjaksolle

* Osa-alue: ajanhallinta
* Status (Ehdotus/Hyväksytty/Hylätty)

### Kuvaus

Käyttäjän valitsema tehtävä asetetaan tavoitteeksi käyttäjän valitsemalle ajanjaksolle. Sama tehtävä voi olla tavoitteena useammalla ajanjaksolla.

Tavoitetyyppi voi olla joku seuraavista:

* tee tehtävä valmiiksi
* työskentele vähintään X tuntia tehtävän parissa
* kuluta enintään X tuntia tehtävän tekemiseen
* harkitse tekemistä


### Tärkeimmät ominaisuusten liittyvät käyttötapaukset (Use Cases)

Täitä käyttötapauksia voidaan tarvittaessa käyttää hyväksyntätesteinä tai pohjana niille.

* [[Tavoitteen asettaminen ajanjaksolle]]


### Mahdolliset käyttäjätarinat (User Storys)

* _Käyttäjänä haluan valita tehtävän ajanjaksolle, jotta tiedän milloin minun pitää se tehdä_


### Ominaisuuteen liittyvät käyttöliittymänäkymät tai mockup

[Mockupin](https://ninjamock.com/s/2T4JL) Planner sivu.


### Ominaisuuteen liittyvät toiminnalliset vaatimukset

1. Tehtävä täytyy pystyä valitsemaan tavoitteeksi usealle ajanjaksolle.
2. Kun tavoite on saavutettu, tämä täytyy näyttää käyttäjälle.


### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

1. Tavoitteen tallennus ei saa normaalitilanteessa kestää yli puolta sekunttia.


### Ominaisuuteen liittyvät rajaukset

N/A


### Ominaisuuuteen liittyävät testitapaukset

| Testi | Testin lähde |
| :-: | :-: |
| [[Tehtävän valinnan vastausaika]] | [[Tavoitteen asettaminen ajanjaksolle#muut-vaatimukset]] |
| [[Tehtävän valinnan epäonnistuminen]] | [[Tavoitteen asettaminen ajanjaksolle#poikkeukset]] |
| [[Tehtävän tavoitteen epävalidit lisätiedot]] | [[Tavoitteen asettaminen ajanjaksolle#poikkeukset]] |
| [[Tavoitteen saavuttamisen näyttö]] | [[Tehtävän valinta ajanjaksolle#ominaisuuteen liittyvät toiminnalliset vaatimukset]] |
| [[Tehtävän valinta usealle ajanjaksolle]] | [[Tehtävän valinta ajanjaksolle#ominaisuuteen liittyvät toiminnalliset vaatimukset]] |


###  Aikataulu

| Status | Pvm |
|:----:|:----:|
| Hyväksytty | 2017-04-02 |
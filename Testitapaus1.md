# Lokalisaation vaihtaminen

## Testitapaus ID : TC001

  * Testitapauksen suunnittelija: Jon

  * Testitapauksen hyväksyjä: Jon

Luontipvm : 29.03.2017

## Päivityshistoria

versio 0.1 - 29.3.2017 - Jon - testitapauksen luonti


## Testitapauksen kuvaus

Vaihtuuko järjestelmän kieli onnistuneesti, kun lokalisaatio muuttuu

## Lähde testille

Testi on suunniteltu seuraavan ominaisuuden ja sen vaatimuksen pohjalta:

[Lokalisaatio](Ominaisuuskuvaus2)

Vaatimus NREQ002 - Kolme kielivaihtoehtoa: suomi, ruotsi ja englanti


## Alkutilanne (Pre-state):

Sivustosta pitää olla luotuna myös ruotsin ja englanninkieliset versiot

## Testiaskeleet (Test Steps)

| Askel | Mitä tehdään | Odotettu tulos
|:-:|:-:|:-:|
|1.| Kirjautuminen arviointisivustolle | Sisäänkirjautuminen
|2.| Vaihdetaan kieliasetusta: Ruotsi| Sivuston kielenä on nyt Ruotsi
|3.| Vaihdetaan kieliasetusta: Englanti| Sivuston kielenä on nyt Englanti
|4.| Vaihdetaan kieliasetusta: Suomi | Sivuston kielenä on nyt Suomi

## Huomioitava testin aikana

Arviointityökalun on tuettava skandinaavista näppäimistöä ja kieltä käyttöjärjestelmästä tai selaimesta riippumatta.
Testin lopputilanne (End-State)

Järjestelmän kieli vaihtuu sen mukaan mikä kieli valitaan

## Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS: Kaikki materiaali ja tekstit ovat halutulla kielellä.

FAIL: Osa materiaalista tai teksteistä on eri kielellä.
# Oikean keskiarvon laskeminen

## Testitapaus ID : TC003

  * Testitapauksen suunnittelija: Jon

  * Testitapauksen hyväksyjä: Jon

Luontipvm : 29.03.2017

## Päivityshistoria

versio 0.1 - 30.3.2017 - Jon - testitapauksen luonti


## Testitapauksen kuvaus

Testin tarkoituksena on testata arviointityökalun keskiarvon laskemista

## Lähde testille

Testi on suunniteltu seuraavan ominaisuuden ja sen vaatimuksen pohjalta:

[Keskiarvon laskeminen](Ominaisuuskuvaus3)

## Alkutilanne (Pre-state):

Arviointityökalun on oltava valmis ja toiminnassa ennen testiä

## Testiaskeleet (Test Steps)

| Askel | Mitä tehdään | Odotettu tulos
|:-:|:-:|:-:|
|1.| Kirjautuminen arviointityökaluun | Käyttäjä on kirjautunut järjestelmään
|2.| Käyttäjä arvioi järjestelmän | Saadaan lopullinen arvosana
|3.| Tallennetaan annettu arviointi | Arviointi on tallennettu
|4.| Arvosanan tarkastaminen | Arvosana on sama kuin annettu

## Huomioitava testin aikana

Arviointiosuuden täytyy olla täytetty kokonaan ennen lopputulosta

## Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS: Arvosana on oikein

FAIL: Arvosana on väärin
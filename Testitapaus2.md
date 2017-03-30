# Eri selainten yhteensopivuus

## Testitapaus ID : TC002

  * Testitapauksen suunnittelija: Jon

  * Testitapauksen hyväksyjä: Jon

Luontipvm : 30.03.2017

## Päivityshistoria

versio 0.1 - 30.3.2017 - Jon - testitapauksen luonti


## Testitapauksen kuvaus

Testin tarkoituksena on testata eri selainvaihtoehtojen toimivuutta arviointityökalun käytössä.

Yleisiä selaimia on:

* Internet Explorer
* Opera
* Chrome
* Firefox
* Safari

## Lähde testille

Testi on suunniteltu seuraavan ominaisuuden ja sen vaatimuksen pohjalta:

[Arviointisivusto](Ominaisuuskuvaus1)

Vaatimus NREQ001	Toimii kaikilla selaimilla


## Alkutilanne (Pre-state):

Arviointityökalun on oltava valmis ja toiminnassa

## Testiaskeleet (Test Steps)

| Askel | Mitä tehdään | Odotettu tulos
|:-:|:-:|:-:|
|1.| Avataan sivusto vuorotellen eri selaimilla | Sivusto toimii
|2.| Kirjautuminen sivustolle | Onnistunut kirjautuminen
|3.| Testataan miten asettelu säilyy | Sivuston ulkoasu pysyy ennallaan
|4.| Skaalaavuutta testataan | Skaalaus toimii
|5.| Ulos kirjautuminen | Käyttäjä on kirjattu ulos järjestelmästä

## Huomioitava testin aikana

Testi on onnistunut vasta kun se voidaan suorittaa kaikilla selaimilla onnistuneesti.

## Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS: Työkalun käyttöön ei vaikuta erilaiset selaimet

FAIL: Työkalun joku ominaisuus ei toimi jollain selaimella
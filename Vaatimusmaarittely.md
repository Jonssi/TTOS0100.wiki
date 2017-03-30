# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](Vaatimusmaarittely#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](Vaatimusmaarittely#sidosryhmät-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](Vaatimusmaarittely#sidosryhmäkuva-stakeholder-map)
* [Asiakaspolku](Vaatimusmaarittely#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](Vaatimusmaarittely#yleiset-käyttötapaukset-general-use-cases)
* [Touchpoint](Vaatimusmaarittely#Touchpoint)
* [Yleiset toiminnalliset vaatimukset](Vaatimusmaarittely#palveluun-liittyvät-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset](Vaatimusmaarittely#palveluun-liittyvät-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [Palvelu MockUp](Vaatimusmaarittely#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](Vaatimusmaarittely#tärkeimmät-tunnistetut-ominaisuudet-features)
* [Testitapaukset](Vaatimusmaarittely#testitapaukset)
* [Lähteet](Vaatimusmaarittely#dokumentit-standardit-ja-lähteet)

## Johdatus

Tehtävän aiheena on Jyväskylän ammattikorkeakoululle opinnäytetyön arvioimistyökalun nykyisen manuaalisen tavan tilalle. Vaatimusmäärittelyssä on tarkoituksena tuoda esiin eri sidosryhmät, käyttäjäprofiilit ja käyttötapaukset. Vaatimusmäärittelyssä tulee ilmi sovelluksen vaaditut ominaisuudet, jotka sovelluksen toimivuuden kannalta ovat välttämättömiä.


### Palvelukuvaus

Jamkista valmistuminen edellyttää opiskelijalta hyväksyttyä opinnäytetyötä. Nykyinen käytäntö opinnäytetyön hyväksymiselle on manuaalinen arviointiprosessi ja mitään valmista sovellusta tai ohjelmaa tähän työhön ei ole.

Tehtävän tavoitteena on luoda selkeä sovellus tai palvelu, jolla saataisiin tämä prosessi helpommaksi opettajille, opiskelijoille ja opinnäytetyön toimeksiantajille. Tarkoituksena olisi vähentää kirjoitustyötä ja manuaalista prosessia, jolloin saataisiin opinnäytetyön arviointi prosessia myöskin nopeutettua.

Sovelluksen tärkein ominaisuus olisi helppokäyttöisyys. Sovelluksen avulla pitäisi voida myös pitää kirjaa opinnäytetöistä, estää plaginointia, sekä auttaa opinnäytetyön tekijää seuraamaan tarkastusta ja arviointia. Sovelluksen käyttö edellyttää kirjautumista määrätyillä tunnuksilla ja eri käyttäjillä on eri oikeuksia nähdä sinne ladattuja opinnäytetöitä

### Vaatimusmäärittelytyön tilaaja

[Karo Saharinen](Profiili1) 

### Vaatimusmäärittelyn toimittaja

Jon Sundberg, K2754

## Asiakastarina

Opiskelija on sopinut työnantajan kanssa opinnäytetyöstä. Opiskelijan ensimmäinen tehtävä on esittää opinnäytetyön aihe koulutusvastaavalle. Koulutusvastaavan hyväksyttyä aihe, hän määrää opiskelijalle kaksi ohjaajaa. Kun opiskelijan tekemä opinnäytetyö on valmis, hyväksyy toinen ohjaaja opinnäytetyön arvioitavaksi. 

Opinnäytetyö ladataa arviointisivustolle, jonka jälkeen kaikille opinnäytetyön arvioitsijoille lähetetään henkilökohtaiset tunnukset opinnäytetyön lukemista, kommentoimista ja arviointia varten. Kun kaikki sivusto on  rekisteröinyt kaikilta tunnuksilta arvioinnin, ohjelma laskee lopullisen keskiarvon ja odottaa koulutusvastaavan hyväksyntää arvioinnille. Kun arviointi on hyväksytty, opiskelija saa lopullisen arvosanan opinnäytetyötapaamisessa.
![](http://i.imgur.com/31P5lOZ.png)


## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

### Arviointisovellusta käyttävät henkilöt:
* Opiskelija: [Jon Sundberg](Profiili2)
* Vertaisopiskelija: [Sbastian Laksonen](Profiili3)
* Ohjaava opettaja1: [Pavel Kolmimarkka](Profiili4)
* Ohjaava opettaja2: [Jarppi Viinakanjoki](Profiili5)
* Toimeksiantaja: [Usko Suihkari](Profiili6)


## Sidosryhmäkuva (Stakeholder map)

Sidosryhmäkuvan tehtävänä on graavisesti selkeyttää sidosryhmän toimivuutta ja sitä kenelle tämä annettu sovellus on suunnattu. 

![](https://i.imgur.com/J7PYw5K.png)

## Asiakaspolku (Customer Journey)



![](https://i.imgur.com/1l9s6d4.png)


## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)

Tuotteen toimivuuden kannalta on vaadittava turvallinen ja helppo käyttö. Tuotteen on oltava vakaasti toimiva ja selkeä, ettei turhaa aikaa kulu toimivuuden etsimiseen. Tuotteen ainoana mahdollisena rajoituksena on penkin ja näppäimistön välissä istuva käyttäjä.


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Sovellus on helppo käyttöinen | Kehitys | Koodari | 
| GENREQ002 | Kirjautuminen vaatii henkilökohtaiset tunnukset | Käyttöympäristö | Admin | 
| GENREQ003 | Arvioinnin täyttö selkeä ja helppo | Kehitys / Suunnittelu | Koodari | 
| GENREQ004 | Minimaalinen riski väärinkäytölle | Kehitys / Ylläpito | Koodari / Käyttäjä | 
| GENREQ005 | Sovelluksen oltava luotettava | Kehitys | Koodari | 



## Yleiset käyttötapaukset (General Use Cases)

[Opinnäytetyön luominen](Usecase1)

[Opinnäytetyön itsearviointi](Usecase2)

![](http://i.imgur.com/ex2xaIA.png)

## Touchpoint

![](http://i.imgur.com/undefined.png)
## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)



| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ001 | JAMK:n käyttäjätunnuksella haku |
| REQ002 | Kun tietoja lisätään lokiin kuittaus |
| REQ003 | Kuin tietoja muokataan lokiin kuittaus |
| REQ004 | Kirjautuminen JAMK:n tunnuksilla |
| REQ005 | Arvioinnista lähetetään kuittaus arvioijan sähköpostiin |
| REQ006 | Tietojen lisäämisen jälkeen arviointisivu luodaan |
| REQ007 | Jos väärää salasanaa syötetään useasti, lähtee ylläpidolle siitä viesti |
| REQ008 | Salasana 5 kertaa väärin, käyttäjältä vaaditaan salasanan vaihtoa |
| REQ009 | Vain annetuilla tunnuksilla kirjautuminen mahdollista |
| REQ010 | Kommenttien lisäämisestä lähetetään arvioijalle sekä opiskelijalle viesti | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| NREQ001 | Toimii kaikilla selaimilla |
| NREQ002 | Kolme kielivaihtoehtoa: suomi, ruotsi ja englanti |
| NREQ003 | Ylläpitotyöt ei aiheuta käyttökatkoja |
| NREQ004 | Samaa työtä pystyy käsittelemään max 15henk. |
| NREQ005 | Toimivuus myös mobiililaitteilla |

### Suorituskykyvaatimukset (Performance Requirements)


| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| PE001 | Haetut tiedot saatava 3sekunnin kuluessa | 
| PE002 | Sovelluksen lähettämät viestit lähtee 5min kuluessa |
| PE003 | Kirjautuminen työkaluun 5s kuluessa |
 


### Tietoturvavaatimukset (Data Security Requirements)


| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| DS001 | Vain määritetyt käyttäjät pystyvät näkemään ja käsittelemään työtä |
| DS002 | Salattu yhteys |
| DS003 | Käyttäjän uloskirjaus, jos 15min ilman käyttöä |


## Palvelu MockUp-prototyyppi


MockUP: https://ninjamock.com/s/MR89H 

[![](http://i.imgur.com/eQismdc.png)](https://ninjamock.com/s/MR89H)

[![](http://i.imgur.com/1GUHcom.png)](https://ninjamock.com/s/MR89H)

## Tärkeimmät tunnistetut ominaisuudet (Features)


| Ominaisuus | Prioriteetti |
| :-: | :-: |
| [Arviointisivusto](Ominaisuuskuvaus1) | Korkea |
| [Kielen valinta](Ominaisuuskuvaus2) | Matala |
| [Keskiarvon laskeminen](Ominaisuuskuvaus3) | Korkea |


### Testitapaukset

| Testi| Testin lähde| Kuka vastaa |
| :-: | :-: | :-: |
| [Lokalisaation vaihtaminen](Testitapaus1) | [Kielen valinta](Ominaisuuskuvaus2)| |
| [Eri selainten yhteensopivuus](Testitapaus2) | [Arviointisivusto](Ominaisuuskuvaus1)| |
| [Oikean keskiarvon laskeminen](Testitapaus3) | [Keskiarvon laskeminen](Ominaisuuskuvaus3)| |
| [Sisäänkirjautuminen](Testitapaus4) | [Arviointisivusto](Ominaisuuskuvaus1)| |
| [Kirjautuminen ulos](Testitapaus5) | [Arviointisivusto](Ominaisuuskuvaus1)| |


### Dokumentit, standardit ja lähteet


*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 



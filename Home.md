# 1. Lighthouse Test


**Website: https://www.buurtcampusoost.nl/**


![image](https://user-images.githubusercontent.com/112856590/197489386-39168ba9-b4af-45ff-94e0-f52e66ef4172.png)


***


## 1.1 Rapport van problemen ❌

**1. Knoppen hebben geen toegankelijke naam.**

* Wanneer een knop geen toegankelijke naam heeft, kondigen schermlezers deze aan als "knop", waardoor deze onbruikbaar wordt voor gebruikers die afhankelijk zijn van schermlezers.

* **Oplossing:**  (name) toevoegen als attribuut `<span class="visuallyhidden">`.


**2. Afbeelding-elementen hebben geen [alt]-attributen.**

* Informatieve elementen moeten streven naar korte, beschrijvende alternatieve tekst. Decoratieve elementen kunnen worden genegeerd met een leeg alt-attribuut.

* **Oplossing:** Toevoegen van  `alt=""` attribuut.

**3. Links hebben geen herkenbare naam.**

* Linktekst (en alternatieve tekst voor afbeeldingen, indien gebruikt als links) die herkenbaar, uniek en focus-baar is, verbetert de navigatie-ervaring voor gebruikers van schermlezers.

* **Oplossing:** Toevoegen van  `<span class="visuallyhidden">` attribuut.

**4. Kop-elementen staan ​​niet in een sequentieel aflopende volgorde.**

* Correct geordende koppen die geen niveaus overslaan, geven de semantische structuur van de pagina weer, waardoor het gemakkelijker is om te navigeren en te begrijpen bij het gebruik van ondersteunende technologieën.

* **Oplossing:** toolbar.

***


## 1.2 Rapport van goede uitkomsten ✅

**1. [aria-*] Attributen komen overeen met hun rollen**

* Elke ARIA `rol` ondersteunt een specifieke subset van `aria-*` attributen. Als deze niet overeenkomen, worden de kenmerken 'aria-*' ongeldig.

**2. [aria-hidden="true"] is niet aanwezig op het document `<body>`**

* Hulptechnologieën, zoals schermlezers, werken inconsistent wanneer `aria-hidden="true"` is ingesteld op het document `<body>`.

**3. [aria-*] Attributen hebben geldige waarden**

* Hulptechnologieën, zoals schermlezers, kunnen ARIA-kenmerken met ongeldige waarden niet interpreteren.

**4. [aria-*] attributes are valid and not misspelled**

* Hulptechnologieën, zoals schermlezers, kunnen ARIA-kenmerken met ongeldige namen niet interpreteren.

**5. Formulier-elementen hebben bijbehorende labels**

* Labels zorgen ervoor dat formulier-besturings-elementen correct worden aangekondigd door ondersteunende technologieën, zoals schermlezers.

**6. [user-scalable="no"] wordt niet gebruikt in het `<meta name="viewport">`-element en het [maximum-scale] attribuut is niet minder dan 5.**

* Zoomen uitschakelen is problematisch voor slechtziende gebruikers die afhankelijk zijn van schermvergroting om de inhoud van een webpagina goed te kunnen zien.

**7. De pagina bevat een kop, een link overslaan of een herkenningspunt**

* Door manieren toe te voegen om repetitieve inhoud te omzeilen, kunnen toetsenbord-gebruikers efficiënter door de pagina navigeren.

**8. Achtergrond- en voorgrond kleuren hebben een voldoende contrastverhouding**

* Tekst met weinig contrast is voor veel gebruikers moeilijk of onmogelijk te lezen.

**9. Document heeft een `<title>`-element**

* De titel geeft gebruikers van schermlezers een overzicht van de pagina en gebruikers van zoekmachines vertrouwen er sterk op om te bepalen of een pagina relevant is voor hun zoekopdracht.

**10. <html> element heeft een [lang] attribuut**

* Als een pagina geen lang-attribuut specificeert, gaat een schermlezer ervan uit dat de pagina in de standaardtaal is die de gebruiker heeft gekozen bij het instellen van de schermlezer. Als de pagina niet in de standaardtaal is, kan de schermlezer de tekst van de pagina mogelijk niet correct aankondigen.

**11. `<html>` element heeft een geldige waarde voor zijn [lang] attribuut**

* Door een geldige BCP 47-taal op te geven, kunnen schermlezers tekst correct aankondigen.

**12. Lijsten bevatten alleen `<li>`-elementen en script ondersteunende elementen (`<script>` en `<template>`).**

* Schermlezers hebben een specifieke manier om lijsten aan te kondigen. Zorgen voor een juiste lijststructuur helpt de uitvoer van de schermlezer.

**13. Lijstitems(`<li>`) bevinden zich in `<ul>`of `<ol>` bovenliggende elementen**

* Schermlezers vereisen dat lijstitems (`<li>`) in een bovenliggende `<ul>` of `<ol>` staan ​​om correct te worden aangekondigd.

***


# 2. Handmatige tests

## 2.1 Keyboard-navigatie Test

* Ik ben gaan navigeren met de (Tab) knop door de website en wat mij als eerst opvalt is dat hij wat linkjes overslaat.

![image](https://user-images.githubusercontent.com/112856590/197504244-6ab6c6aa-8b22-44f7-9757-771de364f46f.png)

* Hieronder is te zien dat de (Tab) niet links begint, maar gelijk naar onder.
![image](https://user-images.githubusercontent.com/112856590/197504496-c0cfe00e-3a2b-478a-bdf2-135abea9962d.png)

***

## 2.2 Screenreader Test

* Ik maakte gebruik van de VoiceOver optie om zo mijn screenreader te testen. Wat mij opviel is dat de informatiestroom wel logisch was, dat zat wel goed, maar alleen alle afbeeldingen hadden geen alt-tekst, waardoor je als beperkte persoon geen idee hebt wat daar nou staat, maar in meeste gevallen waren dat ook afbeeldingen die gebruikt worden voor vormgeving en die tellen natuurlijk niet mee.

* Alle bedieningselementen hebben wel een label, dat hebben ze goed gedaan. Helaas werd de context van de pagina niet opgelezen door de reader, dus alle inhoud van de pagina werd dus overgeslagen en de focus was eigenlijk meer op de linkjes en de uitleg er onder werd dan jammer genoeg niet opgelezen.


***


## 2.3 Interactive elements Test

Interactieve elementen, zoals links en knoppen, moeten te onderscheiden zijn van niet-interactieve elementen. Het is moeilijk voor gebruikers om door een site of app te navigeren als ze niet kunnen zien of een element klikbaar is. 

* De meeste interactieve elementen zijn linkjes op de website, maar de knoppen zijn wel goed te onderscheiden. zie hier onder:

![image](https://user-images.githubusercontent.com/112856590/197801561-b4475d2d-14f0-4061-bcf1-91165be57507.png)

* De linkjes wordt duidelijk weergeven op desktop met een underline, behalve in het menu balkje, hier krijgen de linkjes als je er over heen hovert geen underline. Bij de afbeeldingen is het te zien aan de cursor die veranderd om zo aan te geven dat het element klikbaar is. 


***


## 2.4 Headings and landmarks  Test

* De website geen goed gebruik van h1-h6 hiërarchie was bijna in een logische volgorde. De koppen hebben nog wel verbeteringen nodig met betreft overzichtelijk en ze niet helemaal goed gebruik van een semantisch passende niveau voor primaire, secundaire en tertiaire inhoud.

![image](https://user-images.githubusercontent.com/112856590/197990419-1b7e031f-d5da-4254-bcb4-efe9fc304f09.png)


* De website heeft nog wel een aantal verbeteringspunten met het gebruik van oriëntatiepunten en de rollen daarvan. De regio's van de pagina zijn goed verdeeld, behalve dat er geen gebruik word gemaakt van een `<main>` element. Buurtcampus heeft alle content in een `<section>` gestopt. De website zit ook vol met `<div>` elementen met geen duidelijke landmarks om door de pagina te heen te gaan en er is bijna geen gebruik gemaakt van de aria-roles om functies van een label aan te geven.

![image](https://user-images.githubusercontent.com/112856590/197806686-26122993-8cbd-4d25-ab76-5b3208be6f80.png)



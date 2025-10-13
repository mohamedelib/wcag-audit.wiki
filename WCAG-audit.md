Tijdens deze opdracht ga ik mij bezig houden met de toegankelijkheid van een website. Ik ga verschillende tests uitvoeren. (lighthouse en handmatige tests.)

De website die ik ga testen is een autobedrijfsite van mijn kennis.:
https://www.autobedrijfzaanstreek.nl/

<img width="748" height="269" alt="image" src="https://github.com/user-attachments/assets/77b58c5a-c26d-48e2-9a6b-751532c96783" />

# Wat goed ging: 

De tabvolgorde op de site voelt logisch aan. Je beweegt soepel van het ene onderdeel naar het andere zonder dat je ergens blijft hangen.

Nieuwe content krijgt meteen de juiste focus, waardoor gebruikers niet hoeven te zoeken waar ze gebleven waren.

Alles wat buiten beeld valt, blijft netjes verborgen voor schermlezers. 

Landmark elementen zoals `<main>` en `<nav>` helpen bij een betere toetsenbordnavigatie. Het voelt gewoon natuurlijk aan om door de site te tabben.

Interactieve onderdelen knoppen, formulieren, links laten duidelijk zien wat ze doen en in welke staat ze zijn.

Alles werkt via het toetsenbord, wat fijn is voor wie liever geen muis gebruikt.

De visuele volgorde op de pagina komt overeen met de structuur in de code. Wat je ziet, is dus ook wat een screenreader ziet.

Aangepaste bedieningselementen hebben een goede ARIA-rol gekregen. Alles is netjes beschreven voor technologie die dat nodig heeft.

De ARIA-attributen passen bij hun rol en zijn correct ingevuld. Geen foutjes
 ze zijn juist gespeld.
Alle afbeeldingen hebben een alt-tekst, zodat iedereen begrijpt wat er te zien is, ook zonder zicht.

De site blokkeert niet het inzoomen `[user-scalable="no"]` is niet gebruikt, en dat is zoals het hoort.

ARIA-attributen zijn correct toegepast binnen hun functies.

Alleen de toegestane ARIA-kenmerken zijn gebruikt

Tekst en achtergrond hebben genoeg contrast.

De pagina heeft gewoon een titel, zodat je weet waar je bent in de browser.

De HTML-tag bevat een taalinstelling, en die is correct ingevuld.

Links zijn duidelijk herkenbaar

Lijsten bestaan alleen uit echte `<li> `elementen, en die staan in `<ul>` of `<ol>`.

Knoppen zijn groot genoeg om makkelijk aan te klikken, ook op een telefoon.

ARIA-rollen zijn alleen toegepast waar ze thuishoren.

Afbeeldingen hebben geen overbodige of herhaalde alt-teksten.

## Problemen en oplossingen

Koppen slaan niveaus over
Zorg dat de kopvolgorde logisch blijft, bijvoorbeeld `<h1>` gevolgd door `<h2>`, niet direct door `<h4>`.

Gebruikersfocus blijft vastzitten in een gebied
Controleer pop-ups, modals of sliders. Voeg een duidelijke sluitknop toe en zorg dat de Tab-toets het gebied kan verlaten.

Aangepaste bedieningselementen hebben geen label
Voeg een zichtbaar `<label>` of aria-label toe zodat schermlezers weten wat het element doet.

`[aria-hidden="true"]` bevat focusbare elementen
Zet `tabindex="-1"` op die elementen of verwijder `aria-hidden="true"` als ze interactief moeten zijn.

`<iframe>` of <frame> heeft geen titel
 Voeg een beschrijvende titel toe, bijvoorbeeld:

`<iframe src="video.html" title="Introductievideo"></iframe>`


Links hebben geen herkenbare naam
Geef links duidelijke tekst of gebruik een aria-label, bijvoorbeeld:

`<a href="contact.html" aria-label="Ga naar contactpagina">`
  `<img src="icon.png" alt="">`
`</a>`


Interactieve knoppen zijn toetsenbordtoegankelijk
Werkt prima alles is bereikbaar met de Tab-toets.

Screenreader-ondersteuning
De schermlezer reageert goed op tabnavigatie. De basis van de toegankelijkheid is dus in orde.





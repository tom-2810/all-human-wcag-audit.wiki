# Website

Ik heb gekozen om de website van [Kwantum](https://kwantum.nl/) te testen op Accessibility.


# Rapport


## Score

![Kwantum-accessibility-score](https://user-images.githubusercontent.com/112861614/197744499-b7f9b262-b2a9-45fb-b411-ac6d723a62d0.png)

Accessibility score 57


## Aandachtspunten Lighthouse score

De search knop heeft geen toegankelijke naam. Hierdoor kunnen screen-readers niet weten wat deze knop doet. Daarnaast zullen ze het voorlezen als "button", wat natuurlijk niets zeggend is voor een gebruiker die de search knop minder goed of helemaal niet kan zien. Met tot het gevolg dat deze gebruiker geen gebruik kan maken van de zoekfunctie die Kwantum voor gebruikers zonder zicht beperking/betere contrast-verhoudingen wel kunnen gebruiken. Ook hoor staat 

Het logo binnen de navigatie balk heeft een alt attribute, waardoor de screen-reader "Kwantum" voorleest. Het Kwantum logo is bedoeld als homeknop en deze is dus handig voor het website breed navigeren.

Ook zijn de kleine icoontjes onderaan de pagina niet toegankelijk. Deze `<a>` elementen hebben namelijk geen benaming in de code, waardoor deze onbekend zijn bij screen-readers. Nu is de vraag of deze social media linkjes wel van belang zijn voor het gebruiken van de Kwantum website. Maar of de elementen nou belangrijk zijn of niet, ze moeten voor iedereen toegankelijk zijn. Dat zijn ze nu dus niet.

Daarnaast is contrast niet goed genoeg aanwezig voor diverse content. In de header staan wat kleine items, zoals garantie en hun bezorgservice. Ook zijn is de praktische informatie niet waarneembaar genoeg. Bepaalde tekst is namelijk te klein en dun. Daarom kan niet iedereen de openingstijden en telefoonnummer lezen. Dit zou opgelost kunnen worden door verschillende letter groottes. Maar een nog simpelere manier is het mogelijk maken om te kunnen inzoomen op de website. Helaas is dit in de `meta` uitgeschakeld door `[user-scalable="no"]` of de `[maximum-scale] is kleiner dan 5.


## Handmatige test


### Start with the keyboard

In eerste instantie lijkt de keyboard navigatie door te tabben prima. De focus word duidelijk aangegeven door een border, of in de search bar een knipperende cursor. Helaas is het niet mogelijk om de navigatie items te openen, om gerichter te zoeken. Daarnaast kan ik niet inloggen, aangezien dit knopje word overgeslagen. Met slechts een keyboard is inloggen dus onmogelijk.
Eenmaal bij de reclame blokken aangekomen, verdwijnt de focus. Het is niet meer duidelijk welk item ik selecteer, daarnaast zijn het slechts img, in plaats van een button, a of paragraph. Alle informatie staat in een img.
Onderaan de pagina is een soort van slideshow te vinden met inspiratie afbeeldingen. Deze hebben dan weer wel een border op focus en je kan door de slideshow navigeren. Daaronder zit een footer, hiervoor geldt hetzelfde. Daarentegen worden de social media linkjes eerst overgeslagen en gaat de tab volgorde naar beneden. Vervolgens gaat deze weer omhoog om de social media icons te selecteren. Hier is opzicht niks mis mee, maar is geen consistente aanpak, in vergelijking met de rest van de website.

<img src="https://user-images.githubusercontent.com/112861614/198993048-2cb33994-8ed4-4f77-89e3-fd1ee17a0aea.png" width="800px">


### Try it with a screen reader

De navigatie bestaat netjes uit een unordered list met daarin list items, waardoor de screen readers begrijpt wat er staat. 
De manier waarop Kwantum heeft gekozen om hun content te tonen, zoals aanbiedingen en categorieën is zeer slecht. Alle nodige HTML-elementen zijn namelijk afgebeeld in een `<img>`. Dat betekent dat er geen `<button>` is en geen kopje. Voor een screen-reader zou een goede alt-tekst dus echt van belang zijn. Maar een alt-tekst als: "W44_Rolgordijnen_7-6-12_L", zal de gebruiker niet verder helpen, aangezien de korting mist en dat deze gordijnen op maat zijn. Dit kan opgelost worden met een goede alt-tekst of een aria-label, maar die word ook niet toegepast. Tijdens het testen met het keyboard, kwam ik er ook achter dat de volgorde niet helemaal klopt, maar in dit geval is het geen ramp voor de gebruikerservaring. Daarnaast kan ik geen verschil zien tussen een image met of zonder focus. De Windows verteller toont wel een blauwe border rond andere elementen, maar dit komt niet vanuit Kwantum. Daarentegen beschikken de navigatie items wel over een hover, die goed te onderscheiden is. Hier maakt een screen-reader ook gebruik van.

<img src="https://user-images.githubusercontent.com/112861614/198992659-08b3aeaa-10b8-4403-943a-b6ea88a4b194.png" width="800px">


### Interactive elements en headings and landmarks

Aangezien nagenoeg alle content bestaat uit `<picture>`-elementen zie ik geen headings. Wel heb ik een `<header>` met daarin een `<nav>` kunnen vinden. Onderaan de pagina is goed gebruik gemaakt van het `<footer>`-element. Daarnaast zie ik zo af en toe een `<section>`, maar voor de rest alleen maar `<div>`'s. Voor de searchbalk is een input `type="search"` gebruikt, samen met een button `type="submit"`. Wat wel opvalt is dat deze button `disabled` is, wat ik ook hoorde via de screen-reader.

<img src="https://user-images.githubusercontent.com/112861614/198992293-613e724d-65f2-4537-8e1a-bcf3ac65a14e.png" width="800px">
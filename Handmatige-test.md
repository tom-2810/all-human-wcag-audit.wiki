# ⌨️ Start with the keyboard

In eerste instantie lijkt de keyboard navigatie door te tabben prima. De focus binnen de header en footer word duidelijk aangegeven door een border, of in de search bar een knipperende cursor. Helaas is het niet mogelijk om de navigatie items open te klappen, om gerichter te zoeken. Wanneer ik op enter druk opent de website de bijbehorende link. Daarnaast kan ik niet inloggen, aangezien dit knopje word overgeslagen. Met slechts een keyboard is inloggen dus onmogelijk.
Eenmaal bij de reclame blokken aangekomen, verdwijnt de focus. Het is niet meer duidelijk welk item ik selecteer, daarnaast zijn het slechts `<picture>`'s, in plaats van een button, a of paragraph. Alle informatie staat dus in die picture.
Onderaan de pagina is een soort van slideshow te vinden met inspiratie afbeeldingen voor het interieur. Deze hebben dan weer wel een border op focus en je kan door de slideshow navigeren. Daaronder zit een footer, hiervoor geldt hetzelfde. Daarentegen worden de social media linkjes eerst overgeslagen en gaat de tab volgorde naar beneden. Vervolgens gaat deze weer omhoog om de social media icons te selecteren. Hier is opzicht niks mis mee, maar is geen consistente aanpak, in vergelijking met de rest van de website. Dit is op te lossen met een tab-index.

<img src="https://user-images.githubusercontent.com/112861614/198993048-2cb33994-8ed4-4f77-89e3-fd1ee17a0aea.png" width="800px">


# 🎧 Try it with a screen reader

De navigatie bestaat netjes uit een unordered list met daarin list items, waardoor de screen readers begrijpen wat er staat. 
De manier waarop Kwantum heeft gekozen om hun content te tonen, zoals aanbiedingen en categorieën is zeer slecht. Alle nodige HTML-elementen zijn namelijk afgebeeld in een `<picture>`. Dat betekent dat er geen `<button>` is en geen kopje. Voor een screen-reader zou een goede alt-tekst dus echt van belang zijn. Maar een alt-tekst als: "W44_Rolgordijnen_7-6-12_L", zal de gebruiker niet verder helpen, aangezien de korting mist en dat deze gordijnen op maat zijn. Dit kan opgelost worden met een goede alt-tekst of een aria-label, maar ook die is niet toegepast. Tijdens het testen met het keyboard, kwam ik er achter dat de tab volgorde niet helemaal klopt, maar in dit geval is het geen ramp voor de gebruikerservaring. Ik kan dus geen verschil zien tussen een image met of zonder focus. De Windows verteller toont wel een blauwe border rond andere elementen, maar dit komt niet vanuit Kwantum. Daarentegen beschikken de navigatie items wel over een hover, die goed te onderscheiden is. De screen-reader laat dit ook zien.

<img src="https://user-images.githubusercontent.com/112861614/198992659-08b3aeaa-10b8-4403-943a-b6ea88a4b194.png" width="800px">


# 🚩 Interactive elements en headings and landmarks

Aangezien nagenoeg alle content bestaat uit `<picture>`-elementen zie ik geen headings. Wel heb ik een `<header>` met daarin een `<nav>` kunnen vinden. Onderaan de pagina is goed gebruik gemaakt van het `<footer>`-element. Daarnaast zie ik zo af en toe een `<section>` die als landmark gebruikt zou kunnen worden met een id, maar voor de rest alleen maar `<div>`'s. Voor de searchbalk is een input `type="search"` gebruikt, samen met een button `type="submit"`. Wat wel opvalt is dat deze button `disabled` is, wat ik de Windows verteller ook hoorde zeggen. Om de headings structuur te checken heb ik de Web Developer Chrome Extension gebruikt. Uit dit resultaat bleek de Kwantum website geen enkele heading te bevatten, wat ik al een beetje verwachtte.

<img src="https://user-images.githubusercontent.com/112861614/198992293-613e724d-65f2-4537-8e1a-bcf3ac65a14e.png" width="800px">
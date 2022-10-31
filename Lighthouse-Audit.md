# Website

Ik heb gekozen om de website van [Kwantum](https://kwantum.nl/) te testen op Accessibility.

# Score

![Kwantum-accessibility-score](https://user-images.githubusercontent.com/112861614/197744499-b7f9b262-b2a9-45fb-b411-ac6d723a62d0.png)

Accessibility score 57


# Aandachtspunten Lighthouse score

De search knop heeft geen toegankelijke naam. Hierdoor kunnen screen-readers niet weten wat deze knop doet. Daarnaast zullen ze het voorlezen als "button", wat natuurlijk niets zeggend is voor een gebruiker die de search knop minder goed of helemaal niet kan zien. Met tot het gevolg dat deze gebruiker geen gebruik kan maken van de zoekfunctie die Kwantum voor gebruikers zonder zicht beperking/betere contrast-verhoudingen wel kunnen gebruiken. Ook hoor staat 

Het logo binnen de navigatie balk heeft een alt attribute, waardoor de screen-reader "Kwantum" voorleest. Het Kwantum logo is bedoeld als homeknop en deze is dus handig voor het website breed navigeren.

Ook zijn de kleine icoontjes onderaan de pagina niet toegankelijk. Deze `<a>` elementen hebben namelijk geen benaming in de code, waardoor deze onbekend zijn bij screen-readers. Nu is de vraag of deze social media linkjes wel van belang zijn voor het gebruiken van de Kwantum website. Maar of de elementen nou belangrijk zijn of niet, ze moeten voor iedereen toegankelijk zijn. Dat zijn ze nu dus niet.

Daarnaast is contrast niet goed genoeg aanwezig voor diverse content. In de header staan wat kleine items, zoals garantie en hun bezorgservice. Ook zijn is de praktische informatie niet waarneembaar genoeg. Bepaalde tekst is namelijk te klein en dun. Daarom kan niet iedereen de openingstijden en telefoonnummer lezen. Dit zou opgelost kunnen worden door verschillende letter groottes. Maar een nog simpelere manier is het mogelijk maken om te kunnen inzoomen op de website. Helaas is dit in de `meta` uitgeschakeld door `[user-scalable="no"]` of de `[maximum-scale] is kleiner dan 5.

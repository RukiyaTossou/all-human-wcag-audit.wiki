# Lighthouse

Voor de lighthouse test heb ik de website nieuw-sloten.nl gebruikt. 

![image](https://github.com/RukiyaTossou/all-human-wcag-audit/assets/114156045/eacb3b03-f3b1-4687-a59d-d3ab3d440e50)


Deze pagina heeft een erg lage score gekregen, er zijn een aantal problemen: 

Namen en Labels

* De image <img> hebben geen alt attributen. 
* De links <a> hebben geen zichtbare naam.

Contrast 

*Achtergrond en voorgrond kleuren hebben geen "sufficient contrast ratio". De kleuren Oranje op wit worden gebruikt en dat is voor sommige gebruikers niet te lezen.


# Handmatig
**Keyboard**

Ik ben begonnen met het testen van de website met mijn keyboard. Als je met tab door deze website heen wilt gaan word dat erg lastig. Je ziet geen duidelijke focus ring als je er doorheen gaat. De volgorde is heel erg onlogisch, je begint bij 1 en 2 dan gaat hij 4 dan naar 3 en 5 en soms wordt er een element overgeslagen.
![wiki-tabtest-SVnieuwsloten](https://github.com/RukiyaTossou/all-human-wcag-audit/assets/114156045/2d6ea795-afda-483c-83a2-b001f9d02773)


**Screenreader**
De website heeft een aantal afbeeldingen die geen beschrijving hebben bij de alt, maar ook een aantal links zonder beschrijving. De met een screenreader weet je dus niet wat die link doet of wat voor afbeelding dat is. 

**Headings and landmarks **
In deze website word er wel gebruik gemaakt van een header, main en footer. Ik zie dat eer geen gebruik wordt gemaakt van H1-H6, daardoor gaat de tab test niet goed. In de  html code wordt role="application" niet gebruikt. 

**Interactive elements**
Alle buttons hebben een algemene naam, dus geen naam waardoor je weet wat die button doet en waar die je naartoe brengt.



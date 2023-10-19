# Lighthouse

Voor de lighthouse test heb ik de website nieuw-sloten.nl gebruikt. 

![image](https://github.com/RukiyaTossou/all-human-wcag-audit/assets/114156045/eacb3b03-f3b1-4687-a59d-d3ab3d440e50)


Deze pagina heeft een erg lage score gekregen, er zijn een aantal problemen: 

Namen en Labels

* De image <img> hebben geen alt attributen. 
* De links <a> hebben geen herkenbare naam.

**Contrast**

Achtergrond en voorgrond kleuren hebben geen "sufficient contrast ratio". De kleuren Oranje op wit worden gebruikt en dat is voor sommige gebruikers niet te lezen.


# Handmatig
**Keyboard**

Ik ben begonnen met het testen van de website met mijn keyboard. Als je met tab door deze website heen wilt navigeren is dat soms lastig. Je ziet wel een focus ring als je er doorheen gaat met je tab. Soms raak je de focus ring even kwijt en na een paar keer verschijnt het weer. Dit komt door het menu dat verborgen is.


**Screenreader**

De website heeft een aantal afbeeldingen die geen beschrijving hebben bij de alt, maar ook een aantal links zonder beschrijving. De met een screenreader weet je dus niet wat die link doet of wat voor afbeelding dat is. 
Ik heb in de code van de website gezocht naar "aria". Hier wordt gebruik gemaakt van "aria-hidden", dit wordt dus niet door de screenreader gelezen dat is ook niet nodig. Verder heeft deze website geen "aria-label" of "aria-labelledby" gevonden. 
![image](https://github.com/RukiyaTossou/all-human-wcag-audit/assets/114156045/ff72706a-a027-4b08-b013-a2c166c0dc0c)


**Headings and landmarks**

In deze website word er wel gebruik gemaakt van een header, main en footer. Ik zie dat eer geen gebruik wordt gemaakt van H1-H6, daardoor gaat de tab test niet goed. In de  html code wordt role="application" niet gebruikt dat is goed, omdat als je dat wel gebruikt de standaardtoetsenbordcommando's die schermlezergebruikers gebruiken om door de pagina te navigeren niet meer zullen werken.

**Interactive elements**
Alle buttons hebben een algemene naam, dus geen naam waardoor je weet wat die button doet en waar die je naartoe brengt.



# Lighthouse

Voor de lighthouse test heb ik de website nieuw-sloten.nl gebruikt. 

![image](https://github.com/RukiyaTossou/all-human-wcag-audit/assets/114156045/eacb3b03-f3b1-4687-a59d-d3ab3d440e50)


Deze pagina heeft een erg lage score gekregen, er zijn een aantal problemen: 

**Namen en Labels**

* De afbeeldingelementen hebben geen alt attributen. Voor mensen die de afbeelding niet kunnen zien is dat niet prettig. Ik zou als oplossing voor elke afbeelding een alt attribuut toevoegen.
* 
![image](https://github.com/RukiyaTossou/all-human-wcag-audit/assets/114156045/05da3ddc-e3ad-4ccb-9bfb-b1ddb772dbed)

Dit betekent dat sommige <frame> of <iframe> elementen in de HTML geen titel hebben. Een titel helpt om de inhoud van de frame te beschrijven. Als er een titel wordt toegevoegd kan dit een gebruiker die een schermlezer gebruikt helpen bergrijpen wat ze in de frame kunnen verwachten.  

* De "links" <a> hebben geen duidelijke naam. Dit kan worden verbeterd door een link een naam te geven die zet waar je naartoe gaat als je er op klikt. 
![image](https://github.com/RukiyaTossou/all-human-wcag-audit/assets/114156045/5b681958-27c0-4e6d-8a93-e185848df38d)


**Contrast**

Achtergrond en voorgrond kleuren hebben geen "sufficient contrast ratio". De kleuren Oranje op wit worden gebruikt en dat is voor sommige gebruikers niet te lezen.
![image](https://github.com/RukiyaTossou/all-human-wcag-audit/assets/114156045/88a6eec8-ab40-40fb-95d8-c57ef3794617)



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



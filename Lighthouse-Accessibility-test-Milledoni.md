**Beschrijving**

Ik heb een toegankelijkheidstest uitgevoerd op mijn project van Milledoni.

Screenshot uitslag van het lighthouse accessibility rapport: 
<img width="1917" height="830" alt="ss lighthouse accessibility milledoni" src="https://github.com/user-attachments/assets/21d56109-715e-4f6a-818d-87ce4a5f5887" />

**Problemen **

1. Knoppen hebben geen toegankelijke naam: Als een knop geen toegankelijke naam heeft, kondigen schermlezers deze aan als 'knop', waardoor de knop onbruikbaar wordt voor gebruikers die afhankelijk zijn van schermlezers

oplossing: ervoor zorgen dat elk button-element één van de volgende eigenschappen heeft:

Een zichtbare tekst die gelezen kan worden door schermlezers.
Een niet-lege aria-label-attribuut.
aria-labelledby dat verwijst naar een element met tekst die door schermlezers kan worden gelezen.

2. Contrast: De contrastverhouding van achtergrond- en voorgrondkleuren is niet voldoende: Voor veel gebruikers is tekst met weinig contrast moeilijk of onmogelijk te lezen.

oplossing: Zorg ervoor dat alle tekst voldoende kleurcontrast heeft tussen de tekstkleur (voorgrond) en de achtergrondkleur.

Zorg voor een kleurcontrast van minimaal 4,5:1 voor kleine tekst of 3:1 voor grote tekst, ook als de tekst deel uitmaakt van een afbeelding.
Grote tekst is in de richtlijnen gedefinieerd als 18pt (24 CSS-pixels) of 14pt vetgedrukt (19 CSS-pixels).


**Geslaagde controles:**

1. [aria-*]-kenmerken bevatten geldige waarden: Als ARIA-kenmerken verkeerde waarden hebben, kunnen hulpmiddelen zoals schermlezers ze niet goed begrijpen.

2. Afbeeldingselementen bevatten [alt]-kenmerken: Voor belangrijke afbeeldingen moet een korte, duidelijke beschrijving worden gegeven. Versieringen of decoratieve afbeeldingen hoeven geen beschrijving te hebben en kunnen een lege alt-tekst krijgen.
## Algemene stylesheet

Om de code per html bestand te verminderen, heb ik wat selectors toegevoegd aan <a href="https://github.com/tom-2810/the-client-layout-in-css/blob/main/src/style.css">style.css</a>.
Bijvoorbeeld om iedere basic layout een standaard properties mee te geven, zoals `display: grid` en gap, heb ik `body[id^="basic-layout-"]` gebruikt.
Hiermee voorkom ik dat toekomstige (advanced layout id) dezelfde style krijgt.
Daarnaast heb ik de header, nav, main en footer direct een grid-area gegeven, zodat dit maar één keer hoeft.


## Basic-Layout-1

Aangezien de algemene styling al in style.css staat, hoef ik de elementen alleen nog een plek te geven.
Dit heb ik gedaan door middel van een `grid-template` en `grid-template-areas`, waarin de grid-area benamingen staan verwezen.

[basic-layout-1 ontwerp](https://github.com/tom-2810/the-client-layout-in-css/wiki/Ontwerpen#basic-layout-1)

![Schermopname (1)](https://user-images.githubusercontent.com/112861614/194830377-fd974adc-1f5e-435b-a958-9c3316e6afc7.png)


## Basic-Layout-2

Voor deze layout heb ik wat anders geprobeerd. Met `grid-template` heb ik gemakkelijk één column ingevuld. De grootte van de rows staan direct achter het element, waardoor de code compacter is.

[basic-layout-2 ontwerp](https://github.com/tom-2810/the-client-layout-in-css/wiki/Ontwerpen#basic-layout-2)

![Schermopname (2)](https://user-images.githubusercontent.com/112861614/194830882-9cf3da06-d8ff-4921-af47-72dcef54a04c.png)


## Basic-Layout-3

Nu volgen er een paar layouts die ik op vrijwel dezelfde manier heb opgelost. Met `grid-template` en `grid-template-areas`, maar in plaats van iedere row/column los aan te geven, gebruik ik `repeat()`. Met de fr-unit kan ik precies twee grid modules verdelen over een spatial area.

[basic-layout-3 ontwerp](https://github.com/tom-2810/the-client-layout-in-css/wiki/Ontwerpen#basic-layout-3)

![Schermopname (3)](https://user-images.githubusercontent.com/112861614/194832127-2ca561d3-9195-414f-8870-75f7cf50fc00.png)


## Basic-Layout-4

Zelfde aanpak, maar dan een `repeat()` voor de rows.

[basic-layout-4 ontwerp](https://github.com/tom-2810/the-client-layout-in-css/wiki/Ontwerpen#basic-layout-4)

![Schermopname (4)](https://user-images.githubusercontent.com/112861614/194834220-06023125-1dda-4257-9d3c-30ec97f4b039.png)


## Basic-Layout-5

De eerste en derde row heb ik handmatig aangegeven. Daartussen zit een fr-unit waarmee de tussenruimte word opgevuld.

[basic-layout-5 ontwerp](https://github.com/tom-2810/the-client-layout-in-css/wiki/Ontwerpen#basic-layout-5)

![Schermopname (5)](https://user-images.githubusercontent.com/112861614/194834414-38f1345a-3b31-4499-bb33-d09af7882a5b.png)


## Basic-Layout-6

Om de ruimte tussen twee columns op te vullen gebruik ik `1fr`.

[basic-layout-6 ontwerp](https://github.com/tom-2810/the-client-layout-in-css/wiki/Ontwerpen#basic-layout-6)

![Schermopname (6)](https://user-images.githubusercontent.com/112861614/194834691-b74c56ed-2d35-42fc-9d22-5cdc102eb783.png)


## Basic-Layout-7

Voor deze layout heb ik de grid-area overschreven. Ik geef namelijk per element aan waar de `grid-row-start`, `grid-column-start`, grid-row-end` en grid-column-end` is. Hiervoor gebruik ik de grid-area property waarin alles in één regel kan.

[basic-layout-7 ontwerp](https://github.com/tom-2810/the-client-layout-in-css/wiki/Ontwerpen#basic-layout-7)

![Schermopname (7)](https://user-images.githubusercontent.com/112861614/194835212-5e759118-2217-416f-8728-1fe39b0d1ae9.png)


## Basic-Layout-8

Voor deze layout had ik exact drie columns nodig van dezelfde breedte. Hiervoor heb ik `repeat(3, 1fr)` voor gebruikt.
De bovenste row (dus drie columns) worden gebruikt door de header.

[basic-layout-8 ontwerp](https://github.com/tom-2810/the-client-layout-in-css/wiki/Ontwerpen#basic-layout-8)

![Schermopname (8)](https://user-images.githubusercontent.com/112861614/194835436-b04cd042-b5db-4348-8a63-1d8fb839c46b.png)


## Basic-Layout-9

Om het vierkant linksboven te maken met een 1:1 ratio, heb ik twee dezelfde waardes gebruikt. Door `rem-unit` te gebruiken i.p.v. een percentage blijft de verhouding gelijk, ongeacht de grootte van de `body`.

[basic-layout-9 ontwerp](https://github.com/tom-2810/the-client-layout-in-css/wiki/Ontwerpen#basic-layout-9)

![Schermopname (9)](https://user-images.githubusercontent.com/112861614/194835602-cd16ae01-476e-4d1d-8ecd-d79bf94d7abe.png)

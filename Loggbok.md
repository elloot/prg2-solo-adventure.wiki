# Loggbok

## Vecka 4
### 25/01/2021
Idag har jag lagt upp länkar och filer till dokumentation i mitt repo. Jag har skapat en grov planering, skrivit en beskrivning av projektet och förberett för en framtida JavaDoc samt ett Post Mortem.

Nästa lektion ska jag börja skriva kod, med fokus på att bygga upp de klasser jag tror att projektet kommer behöva med de grundläggande egenskaper som de behöver.

### 26/01/2021
Idag har jag skapat klasser för länkarna och scenerna till soloäventyret samt påbörjat arbetet med GUI:n. Jag har även skrivit JavaDoc för de klasserna jag skapat. Nästa lektion ska jag fortsätta jobbet med GUI:n och skapa en Controller-klass.

## Vecka 5
### 01/02/2021
Idag gjorde jag klart Viewens layout, jobbade på lite JavaDoc och började jobba på en Controller- och en Model-klass. Nästa gång ska jag jobba vidare på min Controller-klass och min databas-klass för att kunna visa soloäventyret i Viewen.

### 02/02/2021
Idag har jag jobbat på en klass för att hantera kopplingen till databasen. Nästa gång ska jag jobba på att läsa datan som krävs till Viewen.

## Vecka 6
### 8/02/2021
Idag har jag gjort soloäventyret spelbart! Jag lade till en `ActionListener` på confirm-knappen som uppdaterar Viewen med nästa scen i äventyret och tillhörande länkar. Under arbetet insåg jag att jag inte behövde använda någon loop som körs tills spelaren kommit till den sista scenen då det är spelarens knapptryckningar som driver spelet framåt. Det jag ska göra nästa gång är att skapa en editor till soloäventyret samt göra förhindra att jag får en massa `NullPointerException`s när spelaren kommit till en av slutscenerna.

### 9/02/2021
Idag har jag börjat jobba på GUI:t för editorn till soloäventyret. Jag tror att jag kommer behöva tänka över hur GUI:t ska se ut i mer detalj nästa lektion, jag trodde att det skulle kunna vara simplare än det faktiskt kommer behöva vara. Den här lektionen fick jag inte mycket gjort på grund av bristfällig arbetsro, så nästa lektion får jag jobba vidare med det jag skulle ha hunnit med den här lektionen (d.v.s. editorn till soloäventyret).

## Vecka 7
### 15/02/2021
Idag har jag designat ett bättre UI till editorn och börjat jobba på att kunna lägga till scener. Jag har skapat metoder som kontrollerar om det går att lägga till en scen. Härnäst ska jag skicka scen-datan till min databashanterare för att lägga till scenen i databasen.

### 16/02/2021
Idag har jag jobbat på ett bättre system för att lägga till scener. Det är nu tydligare hur man ska göra och databasen sköter id-hanteringen. Jag har också gjort så att vissa fönster inte går att skriva i för att förtydliga deras funktioner. Vidare har jag jobbat på att visa vilka stories som finns att ändra på i editorn. Nästa lektion ska jag jobba vidare på att visa scener och länkar i editorn.

### 18/02/2021
Idag har jag jobbat på att visa alla scener och tillhörande länkar i editorn. Numera visas scenerna och länkarna korrekt, utan att man får fel när en scen t.ex inte har några länkar. Jag lade även till några hjälpmetoder för att hålla abstraktionsnivån jämn i koden och fixade en bugg som gjorde att en scens id inte hämtades korrekt från databasen. Nästa gång ska jag jobba på att lägga till länkar.

## Vecka 8
### 22/02/2021
Idag har jag jobbat på att visa rätt data i LinkCreationGUI:en. Man kan nu välja target scene och se vilken scen man kommer skapa länken från. Nästa lektion ska jag göra så att man kan lägga till en länk samt göra så att man kan ta bort länkar och scener.

### 23/02/2021
Idag har jag lagt till möjligheten att kunna lägga till länkar samt att kunna ta bort dem, scener och tillhörande länkar. Jag har även refaktoriserat koden lite och fixat diverse buggar, bland annat null pointer exceptions och att fel text visades vid ett tillfälle.
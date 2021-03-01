# Post mortem

### Inledning

> Här beskriver du kortfattat arbetets syfte/mål, arbetssätt, genomförande. Vad är det för något du ska utveckla? Berätta om din inspiration och idéer.

Målet med arbetet var att skapa ett spelbart och redigerbart soloäventyr i Java. Soloäventyret skulle vara kopplat till en databas och det skulle hämta all den data det behövde från databasen. Arbetet byggde till stor del på det soloäventyr jag tidigare utvecklat som en del av kurserna Webbutveckling 2 och Webbserverprogrammering 1, så det var därifrån jag fick min grund. Inspiration och ideér till möjliga förbättringar av mitt gamla soloäventyr fick jag främst av projektbeskrivningen jag fick av min lärare. Jag arbetade med de delar som fanns med i projektbeskrivningen och hann inte börja arbeta på några egna tillägg.

### Bakgrund

> Här beskriver du den teknik du har använt och motiverar detta. Berätta om ditt planeringsarbete. Redovisa din planering och dess delar. Tester och feedback-arbete.

De tekniker jag använde i det här projektet var främst objektorienterad programmering (OOP), Model View Controller-tänket (MVC), en databas och GUI.

MVC var den centrala tekniken för det här projektet. Den använde jag då den underlättar arbetet väldigt mycket i det här fallet. Ett soloäventyr har en tydlig struktur som lämpar sig väl för MVC. En modell håller reda på scenerna och länkarna som användaren behöver för att kunna spela, en controller hämtar rätt scen och tillhörande länkar och skickar dem till vyn som i sin tur visar upp en scen med länkar för användaren. Användaren får sedan göra ett val (vilken länk den vill gå vidare med) som registreras av controllern som sedan hämtar rätt data från modellen. På så vis fortsätter soloäventyret tills det är slut. Att dela in programmet i en modell, en vy och en controller gör det lättare att felsöka programmet om något går fel då det snabbt går att identifiera vilken komponent som felet uppstår i. Det gör det även lättare att bygga vidare på projektet då man kan jobba med varje komponent enskilt, vilket gör det lättare att hålla isär problemen och lösa dem var för sig.

Objektorienterad programmering har jag jobbat med då det lämpar sig väldigt bra för MVC. Att kunna ha en klass för varje komponent och sedan kunna dela in de klasserna i ännu mindre klasser gör det lätt att följa MVC. Min modell bestod till exempel av en huvudklass som höll reda på mindre klasser, en för scenerna och en för länkarna. Att använda OOP gjorde det även lätt för mig att implementera redigeringsmöjligheten i programmet. Eftersom jag redan hade klasser med tillhörande egenskaper för scenerna och länkarna var det lätt för mig att hitta den data jag behövde ändra på och sedan ändra på den. Jag hann inte göra så att användaren kunde ändra exempelvis vilken scen en länk hörde till, men att kunna skicka ett objekt med all data mellan metoder istället för att behöva skicka alla delar av en scen eller en länk separat gjorde det mycket lättare att hålla reda på vilken scen eller länk som håll på att tas bort. Det ökade även läsbarheten då programmet blir betydligt mer konsist med ett objektorienterat tänk.

Databasen använde jag för att ha ett stukturerat sätt att spara länkarna och scenerna. Eftersom soloäventyret skulle vara redigerbart och för att det lättare skulle gå att flytta mellan olika enheter passade det bra att spara det i en databas, istället för till exempel i minnet eller i en textfil. Det är lättare att ha en databas som man kan nå dynamiskt via internet än att ha en textfil som måste transporteras mellan datorer. Det är dessutom lättare att hålla en bra struktur i sin datalagring i en databas. I MySQL (den databas som användes) finns det tydliga datatyper som gör det enkelt att läsa in datan i ett hårt typat språk som Java. Det är även bra att kunna dela upp varje del av modellen som behöver sparas (scener och länkar) i olika tabeller. En tabell blir i det fallet som en klass i Java, vilket underlättar arbetet med att läsa in datan i programmet när det körs.

GUI:t jag skapade krävdes för att användaren överhuvudtaget skulle kunna spela soloäventyret.

### Positiva erfarenheter

> Här beskriver du vad som har gått bra i ditt projekt och analyserar varför.

### Negativa erfarenheter

> Här beskriver du det som du anser har gått mindre bra med ditt projekt och analyserar hur du kan undvika detta i framtida projekt.

### Sammanfattning

> Här redovisar du dina slutsatser, erfarenheter och lärdomar. Reflektera över din produkt och dess/dina utvecklingsmöjligheter. Vad kan vidareutvecklas och finns det utrymme att bygga vidare på projektet?
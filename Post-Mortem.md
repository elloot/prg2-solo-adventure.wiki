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

GUI:t jag skapade krävdes för att användaren överhuvudtaget skulle kunna spela soloäventyret. Det hade för uppgift att, som alla andra GUI:n, visa data för användaren och låta den interagera med programmet. Jag byggde GUI:t i Swing då det är ett enkelt ramverk som är något begränsat men duger gott till ett soloäventyr. Det krävs inga avancerade funktioner för att kunna visa en textruta med information om den nuvarande scenen och en dropdown med valen användaren kan göra. När det kom till editorn blev det lite klurigare att jobba i Swing då det är något begränsande. Jag behövde till exempel skapa nya fönster för att ge användaren möjlighet att skapa länkar, men att använda Swing vara ändå det bästa alternativet då jag skrev programmet i Java och jobbade i IntelliJ som har en inbyggd editor till Swing.

Min planering till det här projektet blev inte jättebra. Jag hade en grundläggande tanke kring vilka bitar jag skulle behöva till projektet och när jag skulle behöva vara klar med dem, men jag skapade ingen detaljerad planering. Den bestod egentligen av övergripande mål som var ganska svåra att uppnå. Jag hade till exempel "Skapa en klass för en Controller" som en punkt i min planering, något som är ganska svårt att "checka av". Man blir aldrig riktigt klar med en klass och det finns alltid saker man ändrar i den när man bygger vidare på projektet. På grund av detta hade jag ofta kvar saker jag skulle ha gjort en vecka tidigare kvar på min planering för den nuvarande veckan och det blev svårt att följa hur jag egentligen låg till. Jag har tidigare lärt mig att det är viktigt att skapa en bra planering som har tydliga och lättmätta delmål, men eftersom vi precis blivit klara med ett väldigt liknande projekt innan denna uppgift kände jag att jag inte behövde någon detaljerad planering. Detta visade sig vara fel och jag fick under projektets gång justera min planering flertalet gånger och visste aldrig riktigt om jag kunde säga att jag var klar med det jag skulle ha gjort eller inte. Detta ska jag förbättra i kommande projekt.

För att testa mitt soloäventyr spelade jag själv igenom det och lät kompisar testa både det och editorn. Genom dessa tester upptäckte jag diverse buggar som jag annars inte vetat om. Till exempel fick jag ett `null`-fel när jag kom till en av slutscenerna i äventyret, då programmet försökte läsa in länkar till en scen som inte hade några länkar. Detta kunde jag då genom testerna upptäcka och enkelt lösa, vilket var bra då det hade försämrat användarupplevelsen märkbart.

### Positiva erfarenheter

> Här beskriver du vad som har gått bra i ditt projekt och analyserar varför.

Något som gick bra i mitt projekt var arbetandet med OOP och MVC. Jag hade god förförståelse för både MVC och OOP, vilket gjorde det lätt för mig att bygga upp ett system som använde dessa. Min förförstålse gjorde det även lätt för mig att hitta hjälp på internet då jag körde fast och jag hade aldrig särskilt svårt att bygga vidare på mina kunskaper. En stor anledning till att något går bra i ett större projekt är ofta att man sedan tidigare lärt sig grunderna till den teknik man ska använda, vilket gör det lättare att fokusera på de nya utmaningarna som uppstår längs vägen. Jag hade ganska bra koll på MVC och OOP sedan tidigare, vilket gjorde att jag kunde fokusera på att skriva läsbar kod och fundera ut hur jag skulle strukturera min databas-klass.

### Negativa erfarenheter

> Här beskriver du det som du anser har gått mindre bra med ditt projekt och analyserar hur du kan undvika detta i framtida projekt.

Jag har redan beskrivit hur min planering gick dåligt. 

### Sammanfattning

> Här redovisar du dina slutsatser, erfarenheter och lärdomar. Reflektera över din produkt och dess/dina utvecklingsmöjligheter. Vad kan vidareutvecklas och finns det utrymme att bygga vidare på projektet?
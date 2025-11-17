# Leta ljudramverk
Leta ramverk för att hantera ljud, eftersom spelet bygger på att flera ljudspår ska kunna spelas samtidigt men hanteras separat. Ramverk för spelutveckling var en rimlig startpunkt, eftersom spel nästan alltid innehåller musik och ljudeffekter. Hittade Phaser, och efter att ha kollat in diverse åsikter online om ramverket, började kolla vad den hade för möjligheter kring ljudhantering. Tog en avstickare för att se vilka ramverk eller bibliotek som kunde användas i Java för att hantera ljud, med syfte att ha “hela spelet” i backend, men det verkade som att latency skulle bli ett mer prominent problem än med Phaser, så Phaser valdes.


# Släta ut rynkor i spellogikens flöde
Kollade runt och bollade kring hur logiken ska uppfatta en kollision mellan spelkaraktären och items. Eftersom spelet är en continuous side-scroller, måste det finnas någon typ av collision detection. Denna behöver också interagera med ljudspåren, eftersom deras volym ska ändras beroende på kollisioners vara eller icke vara.

## Takeaways
-Använd collision detection för att trigga specifika reaktioner från ljudbilden
-Se till att volume fades inte blir stacked. Dvs bl.a. om flera items missas, triggas inte en ny fade


# Frontend/Backend-arkitektur, version 1
Tilldelar frontend och backend sina ansvar:
Frontend tar emot användarinput, det visuella, och ljud
Backend simulerar världen (spelarens position, items, kollision)

## Takeaways
-Logikkedjan för själva spelet:
Frontend tar emot användarinput ->
Backend får input och uppdaterar spelet därefter, skickar statusuppdateringar till frontend ->
Frontend får uppdateringar från backend och manipulerar ljudbilden därefter


# Latens
Det är väldigt viktigt, framförallt i ett rytmspel, att latensen hålls till ett minimum. Den kan påverkas av flera saker, i mitt spels fall framförallt serialization, dvs formatet som meddelanden som skickas mellan front- och backend är i, och geografisk närhet till servrar. När det gäller serialization finns tre varianter jag skulle kunna använda: JSON, message, och binary. JSON är det enklaste att använda, och eftersom varje message som skickas till frontend är ganska liten, bör det inte påverka latensen till en relevant grad. 

## Takeaways
-Använda WebSockets för snabbare kommunikation mellan klient och server
-Det bör vara ok att skicka meddelanden mellan front- och backend som JSON
-Deployment genom Render kommer att vara lugnt om jag väljer Frankfurt som region, eftersom det ligger <810 km från Stockholm
-Kom ihåg att kolla in WebSocket upgrade requests i mitt serverramverk!
-Använd interpolation för att få en mjuk övergång mellan backend-uppdateringar
-Om spelet upplevs som laggigt när ljudbilden endast påverkas av backendens uppdateringar, kan en collision prediction läggas till i frontend


# Frontend/Backend-arkitektur, version 2
Efter lite mer funderande och bollande kom frågan om latens i just rytmspel upp, och frågan om just hur liten den behöver vara för att ett spel där grafiken exakt ska matcha ljud inte ska kännas “off”. Latensen behöver vara extremt liten för att en spelare ska ha en bra spelupplevelse; nästan mindre än något annat typ av spel, till och med vissa shooters kan klara större latens. Eftersom en poäng med spelmekaniken är att spelaren ska känna att de fångar “items” på specifika ställen i ljudspåret, behöver latensen mellan grafik och ljudreaktion vara så liten som möjligt. Detta innebär att kollisionslogiken behöver finnas i frontend. Dock ska backend fortfarande ha ansvar för att validera frontendens logik, så att fusk med poäng inte kan förekomma från klientsidan. Detta kan möjligtvis göras med en sk shadow simulation.

## Takeaways



# CORS med WebSockets
Det är möjligt att CORS kan skapa problem när det gäller kopplingen mellan frontend och backend. CORS blockerar egentligen inte WebSockets, men den första WebSocket handshaken börjar som en HTTP(S) request, som Spring Boot kan applicera CORS policys på. Jag tittade på proxying, dvs att ha backend och frontend under samma endpoint, men för det skulle en webserver (Node/Express/Nginx) behöva köra 24/7 och ta upp CPU konstant. Det skulle också göra att min frontend inte längre är en statisk deployment, och jag skulle inte längre ha enkelheten och den låga kostnaden som kommer med statisk hosting. När frontend och backend istället är separata tjänster på Render kan de skala oberoende av varandra, och framförallt kan en omdeployas utan att den andra påverkas.

## Takeaways
-Bör vara lugnt om man har en configfil som implementerar WebSocketConfigurer
-Render har default HTTPS/WSS setup som bör vara behjälplig
-Proxy kommer inte implementeras


# Val av databas
Vad jag behöver av min databas:
Always-on (körs alltid i molnet, oberoende av min lokala maskin)
Gratis
Enkel datamodell
SQL (för “uppdatera om newHighscore > oldHighscore”, truncate)
Enkel att integrera med Java
Fungerar med Render backend, gärna inom samma region för låg latens

### Render PostgreSQL:
Går att använda med Flyway och går att migrera
Fördel att ha en leverantör för frontend, backend, och databas
Enkel att koppla till
Ingen CORS pga backend-db kopplingen aldrig lämnar Renders interna nätverk
Väljs bort pga gratisversion fungerar bara i 30 dagar

### Neon:
Funkar med Flyway
Tar inte bort data efter inaktivitet
Viss latens vid uppstart, men påverkar inte spelet i sig - jag är villig att kompromissa

### Supabase:
Går bort pga tar bort databaser efter 90 dagars inaktivitet, hade annars varit ett bra alternativ till Render Postgres

## Takeaways
-Neon kommer nog bli mitt förstahandsval


# CI/CD
Jag visste att jag ville ha någon typ av separation mellan dev branch och main branch, och Render har inbyggd funktionalitet för det. Det är viktigt för mig att ha en tydlig separation mellan miljöer för dev och prod, ett undvikande av CORS-konflikter mellan miljöerna, och auto-deployment från pushar.
Det är mest troligt att jag kommer ha dubbletter av allt: frontend-url, backend-deployment och db. De olika connection strings för databaserna läggs in i Render som miljövariabler.

## Takeaways
-Fundera på om jag vill ha en render.yaml fil, för extra tydlighet
-Använda Flyway för att uppdatera db-scheman när jag pushar till main
-Möjligt att tömmandet av db-tabellerna kan göras genom ett cron job, finns under “databasproblematik”
-En db-util klass kan skapas för att hantera “cold starts” till neon-db


# Desktop vs mobil + skärmstorlek
Mobilers web fungerar väldigt annorlunda från datorers. Jag funderade först mycket över optimering, eftersom mobiler är så mycket svagare, men kom efter ett tag fram till att det är troligen mycket mer huvudvärk än det är värt att ens försöka få spelet att fungera på både dator och mobil redan från början. Under den diskussionen kom Kotlin multiplatform och React Native upp. En stor del av problematiken hade också att göra med skärmorientering och storlek.

## Takeaways
-Antingen statisk (fast) storlek eller responsiv (m bibehållen aspect ratio) storlek m phaser
-Nice to have: framtida compiler/wrapper till mobil (cordova, Capacitor, etc)


# “Hot reloading” med icke-monolitisk app



# Möjlig databasproblematik
Tre saker som jag funderar över:
Den enda input jag behöver från spelaren är en unik emailadress och ett namn för leaderboarden. Behöver jag även ett autogenererat id för varje spelare?
Ja, det är nog säkrast så. Att ha en SERIAL/UUID el dyl som primärnyckel 
Stable primary key:
Using a surrogate id (SERIAL or BIGSERIAL or UUID) as the primary key avoids potential issues if you ever allow email changes, or if you integrate with other systems.
Faster indexing:
Integer/UUID indexes are smaller and faster to compare than variable-length email strings.
Cleaner foreign keys:
If you later have related tables (e.g., user_settings, email_history, rewards), you can reference user_id rather than email.
Safety in updates:
Avoids string-matching bugs or case sensitivity issues with email comparisons (example@Gmail.com vs example@gmail.com).
Future-proofing:
You might add auth tokens, sessions, or “anonymous” users later that don’t have an email — an id keeps schema flexible.

Skall jag hämta en spelares id genom email först och sedan uppdatera deras poäng genom id, eller uppdatera poäng genom email direkt?
Prevent string-based errors
Find player by email → get id → update by id
Why this is best
Safety & clarity: You perform a single SELECT to verify the player exists (and get the ID).
Consistency: All updates and foreign keys use player_id, not raw email strings.
Transaction control: You can wrap “find → insert/update” logic in a single SQL transaction to avoid race conditions.

Kan spelardata försvinna mellan att data flyttas över från en tabell till en annan och att den första tabellen töms?
Kort svar ja, om de två kommandona är separata finns den risken. LOCK för att vara extra säker på att ingenting förändras i tabellen mellan att “flytta + truncate” aktionen startas och när den är helt avslutad
The transaction is atomic — either both the insert and truncate happen, or neither does.

Hur ser jag till att mina scheduled tasks körs?
Spring Boot scheduler! @Scheduled metod inuti en @Component 
“Cold start” problem: se till att det finns timeoutlogik och logik som kör om websocketanrop som misslyckas. Se till att frontend ger information till användaren i form av “connecting…” el.dyl. Det är också möjligt att sätta cron jobs så att backenden aldrig sover

## Takeaways
3 SQL-kommandon kan låsa en tabell, skicka multipla queries, och sedan låsa upp tabellen igen


# To Webflux or not to Webflux; that is the question
När det gäller 

What’s the relationship between WebFlux and WebSockets?    WebFlux is a reactive web framework that includes reactive WebSocket support — great for many concurrent players.
Pros    High scalability, efficient concurrency, perfect for WebSocket-heavy apps.
Cons    More complex, harder debugging, blocking JDBC breaks reactivity. (i am not using JDBC i am using R2dbc which is non-blocking)
This snippet shows the minimal reactive structure of a WebFlux WebSocket backend:
Every client connection is a Flux of incoming and outgoing messages.
Everything is asynchronous and non-blocking.
You can scale to thousands of open connections easily.

## Takeaways
Put takeaways here lol


# Item mapping genom ljud


## Takeaways


# Förifyllda loginfält
En användare kommer att behöva ange sitt leaderboard-namn (som kan overwrite) och emailadress varje gång de spelar. För att de inte ska behöva knappa in dessa varje gång de besöker webbsidan, bör någonting läggas till som låter fälten vara förifyllda med det senaste de fylldes i med. OBS detta ska dock inte vara någon slags “perpetual login state” som man skulle få med exempelvis en remember-me cookie - det är endast fälten som ska påverkas.

## Takeaways
-Localstorage känns som en lagom komplex lösning. Den är helt på klientens sida och sparas även när webbläsaren stängs ner, men är lätt för klienten att ta bort. OBS måste ha med en checkbox el dyl så att klienten kan välja till eller bort det här alternativet
# Find audio processing framework
Looking for a framework to handle audio, as the game is based on multiple audio tracks being able to be played simultaneously but be handled separately. A game development framework was a reasonable starting point, as games almost always contain music and sound effects. Found Phaser, and after checking out various opinions online about the framework, started looking into which possibilites it had for audio handling. Took a detour to see which frameworks or libraries could be used in Java to handle audio, with the aim of having the “whole game” in the backend, but it seemed like latency would be a more prominent problem than with Phaser, so Phaser was chosen.


# Ironing out wrinkles in the flow of game logic
Looked around and brainstormed how the logic should detect a collision between the player character and items. Since the game is a continuous side-scroller, there must be some type of collision detection. This also needs to interact with the audio tracks, since their volume should change depending on whether or not there is a collision.

**Edit:** The collision detection and audio tracks actually do NOT need to interact. Instead, an item sprite spawn map based on each audio track will spawn items, and Phaser's integrated collision detection will trigger fades in the audio.

## Takeaways
* Use collision detection to trigger specific reactions from the soundscape
* Make sure volume fades are not stacked. This means that if several items are missed, a new fade is not triggered.


# Frontend/Backend Architecture, version 1
Assign frontend and backend their responsibilities:
* Frontend receives user input, handles visuals + audio
* Backend simulates the world (player position, items, collision)

## Takeaways
Logic flow for the game itself:
* Frontend receives user input ->
* Backend receives input and updates the game accordingly, sends status updates to frontend ->
* Frontend receives updates from backend and manipulates the audio accordingly


# Frontend/Backend Architecture, version 2
After more thinking and brainstorming, the question of latency in rhythm games came up, specifically the question of just how low it needs to be for a game where the graphics exactly match the sound not to feel “off”. The latency needs to be extremely low for a player to have a good gaming experience; almost less than any other type of game, as even some shooters can handle higher latency. Since one point of the game mechanics is that the player should feel like they are catching “items” at specific places in the soundtrack, the latency between graphics and audio reaction needs to be as low as possible. This means that the collision logic needs to be in the frontend. However, the backend should still be responsible for validating the frontend logic, so that cheating with points cannot occur from the client side. This could possibly be done with a so-called shadow simulation.

## Takeaways
* To minimize latency, essentially all (reactive) game logic must be housed on the frontend. Audio tracks, maps, etc, can be fetched from the backend or an API, as they can be preloaded, but the collision detection -> audio reaction logic must be in the frontend.


# Latency, version 1
It is very important, especially in a rhythm game, that latency is kept to a minimum. It can be affected by several things, in this game's case mainly serialization, i.e. the format that messages sent between front- and backend are in, and geographical proximity to servers. When it comes to serialization, there are three variants I could use: JSON, message, and binary. JSON is the easiest to use, and since each message sent to the frontend is quite small, it should not affect latency to a relevant degree.

## Takeaways
* Use WebSockets for faster communication between client and server
* It should be ok to send messages between front- and backend as JSON
* Deployment through Render will be smooth if Frankfurt is chosen as region, since it is <810 km from Stockholm
* Remember to check WebSocket upgrade requests in my server framework!
* Use interpolation to get a smooth transition between backend updates
* If the game feels laggy when the audio is only affected by the backend updates, a collision prediction can be added to the frontend


# CORS with WebSockets
It is possible that CORS can create problems when it comes to the connection between the frontend and the backend. CORS does not actually block WebSockets, but the first WebSocket handshake starts as an HTTP(S) request, to which Spring Boot can apply CORS policies. Proxying, i.e. having the backend and frontend under the same endpoint, was considered, but for that a web server (Node/Express/Nginx) would have to run 24/7 and take up CPU constantly. It would also mean that the frontend would no longer be a static deployment, and would lose the simplicity and low cost that comes with static hosting. When the frontend and backend are instead separate services on Render, they can scale independently of each other, and most importantly, one can be redeployed without affecting the other.

## Takeaways
* Should be safe if there is a config file that implements WebSocketConfigurer
* Render has default HTTPS/WSS setup which should be helpful
* Proxy will not be implemented


# Choice of database
Database requirements:
* Always-on (always running in the cloud, independent of local machine)
* Free
* Simple data model
* SQL (for “update if newHighscore > oldHighscore”, truncate)
* Easy to integrate with Java
* Works with Render backend, preferably within the same region for low latency

### Render PostgreSQL:
* Can be used with Flyway and can be migrated
* Advantage of having one provider for frontend, backend, and database
* Easy to connect
* No CORS because the backend-db connection never leaves Render's internal network
* Deselected because free version only works for 30 days

### Neon:
* Works with Flyway
* Doesn't delete data after inactivity
* Some latency on startup, but doesn't affect the game itself - willing to compromise

### Supabase:
* Deselected due to deleting databases after 90 days of inactivity, would otherwise have been a good alternative to Render Postgres

## Takeaways
* Neon will likely be firsthand choice


# CI/CD
Some kind of separation between dev branch and main branch is required, and Render has built-in functionality for that. It is important to have a clear separation between dev and prod environments, avoiding CORS conflicts between environments, and auto-deployment from pushes.
It is most likely that there will be duplicates of everything: frontend-url, backend-deployment and db. The different connection strings for the databases are passed into Render as environment variables.

## Takeaways
* Consider a render.yaml file, for extra clarity
* Use Flyway to update db schemas when pushing to main
* Possibly the emptying of the db tables can be done through a cron job: See more under “Database issues”
* A db-util class can be created to handle “cold starts” to neon-db


# Desktop vs mobile + screen size
Mobile web works very differently from desktop computers. There were initially many thoughts regarding optimization, since mobile is so much weaker, but after a while the conclusion was drawn that it is probably much more of a headache than it is worth to even try to make the game work on both desktop and mobile from the start. During that discussion, Kotlin multiplatform and React Native came up. A large part of the problem also had to do with screen orientation and size.

## Takeaways
* Either static (fixed) size or responsive (maintained aspect ratio) size with Phaser
* Nice to have: future compiler/wrapper for mobile (Cordova, Capacitor, etc)


# “Hot reloading” with non-monolithic app



# Database considerations 1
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


# Database considerations 2
Skall jag hämta en spelares id genom email först och sedan uppdatera deras poäng genom id, eller uppdatera poäng genom email direkt?
Prevent string-based errors
Find player by email → get id → update by id
Why this is best
Safety & clarity: You perform a single SELECT to verify the player exists (and get the ID).
Consistency: All updates and foreign keys use player_id, not raw email strings.
Transaction control: You can wrap “find → insert/update” logic in a single SQL transaction to avoid race conditions.

# Database considerations 3
Kan spelardata försvinna mellan att data flyttas över från en tabell till en annan och att den första tabellen töms?
Kort svar ja, om de två kommandona är separata finns den risken. LOCK för att vara extra säker på att ingenting förändras i tabellen mellan att “flytta + truncate” aktionen startas och när den är helt avslutad
The transaction is atomic — either both the insert and truncate happen, or neither does.

# Database considerations 4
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


# Item mapping through audio
Technically it won't be "through" audio, it seems like making a map manually from the audio file is the easiest way to do it

## Takeaways


# Pre-filled login fields
A user will need to enter their leaderboard name (which can be overwritten) and email address every time they play. To avoid having to type these in every time they visit the website, something should be added that allows the fields to be pre-filled with the last information they entered. Note, however, that this should not be some kind of “perpetual login state” like one would get with a remember-me cookie - only the fields should be affected.

## Takeaways
* Localstorage appears to be a reasonably complex solution. It is entirely on the client side and is saved even when the browser is closed, but is easy for the client to remove. Note that there must be a checkbox or similar so that the client can select or remove this option
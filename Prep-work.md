# Find audio processing framework
Looking for a framework to handle audio, as the game is based on multiple audio tracks being able to be played simultaneously but be handled separately. A game development framework was a reasonable starting point, as games almost always contain music and sound effects. Found Phaser, and after checking out various opinions online about the framework, started looking into which possibilites it had for audio handling. Took a detour to see which frameworks or libraries could be used in Java to handle audio, with the aim of having the “whole game” in the backend, but it seemed like latency would be a more prominent problem than with Phaser, so Phaser was chosen.


# Ironing out wrinkles in the flow of game logic
Looked around and brainstormed how the logic should detect a collision between the player character and items. Since the game is a continuous side-scroller, there must be some type of collision detection. This also needs to interact with the audio tracks, since their volume should change depending on whether or not there is a collision.

**Edit:** The collision detection and audio tracks actually do NOT need to interact. Instead, an item sprite spawn map based on each audio track will spawn items, and Phaser's integrated collision detection will trigger fades in the audio.

## Takeaways
* Use collision detection to trigger specific reactions from the soundscape
* Make sure volume fades are not stacked. This means that if several items are missed, a new fade is not triggered.


# Frontend <-> Backend Architecture, version 1
Assign frontend and backend their responsibilities:
* Frontend receives user input, handles visuals + audio
* Backend simulates the world (player position, items, collision)

## Takeaways
Logic flow for the game itself:
* Frontend receives user input ->
* Backend receives input and updates the game accordingly, sends status updates to frontend ->
* Frontend receives updates from backend and manipulates the audio accordingly


# Frontend <-> Backend Architecture, version 2
After more thinking and brainstorming, the question of latency in rhythm games came up, specifically the question of just how low it needs to be for a game where the graphics exactly match the sound not to feel “off”. The latency needs to be extremely low for a player to have a good gaming experience; almost less than any other type of game, as even some shooters can handle higher latency. Since one point of the game mechanics is that the player should feel like they are catching “items” at specific places in the soundtrack, the latency between graphics and audio reaction needs to be as low as possible. This means that the collision logic needs to be in the frontend. However, the backend should still be responsible for validating the frontend logic, so that cheating with points cannot occur from the client side. This could possibly be done with a so-called shadow simulation.

## Takeaways
* To minimize latency, essentially all (reactive) game logic must be housed on the frontend. Audio tracks, maps, etc, can be fetched from the backend or an API, as they can be preloaded, but the collision detection -> audio reaction logic must be in the frontend.


# Frontend Architecture, version 1
src/
  scenes/
    BootScene.ts       // for preloading minimal assets
    MenuScene.ts       // start menu
       gameplay
          GameplayScene1.ts
  sprites/
    PlayerSprite.ts
    MusicNoteSprite.ts
  assets/
    img/
    spritesheets/
    songmaps/
  main.ts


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
Mobile web works very differently from desktop computers. There were initially many thoughts regarding optimization, since mobile is so much weaker, but after a while the conclusion was drawn that it is probably much more of a headache than it is worth to even try to make the game work on both desktop and mobile from the start. During that discussion, Kotlin multiplatform and React Native came up. A large part of the problem also had to do with screen orientation and size. The latest consideration is whether to have a fixed width and let only the height depend on the local browser window.

## Takeaways
* Either static (fixed) size or responsive (maintained aspect ratio) size with Phaser
* Nice to have: future compiler/wrapper for mobile (Cordova, Capacitor, etc)


# “Hot reloading” with non-monolithic app
Separate dev and prod environments?


# Database considerations 1
The only input I need from the player is a unique email address and a leaderboard name. In addition to this, I will also have an auto-generated UUID as a primary key.

## Reasons
* Using an ID as primary key helps avoid potential issues if other systems are integrated in the future, or if email changes will be permitted
* UUIDs are faster to handle than email strings
* Potential related later tables will be easier to integrate via UUID reference
* Avoids case sensitivity and string-matching issues


# Database considerations 2
When updating a user's score, the user will first need to be found in the database via their email. Is it necessary to make findUserByEmail and updateScoreById separate calls, as opposed to finding the user and updating their score in one fell swoop? The concluded answer is yes.

## Reasons
* A single first GET acts as a layer of security to verify that the user exists in the database
* Using UUIDs to manipulate data in the database as opposed to length-variable strings ensures better consistency


# Database considerations 3
The database flow generally consists of some data from a table (T1) being moved to a new table (T2), whereafter T1 is truncated. If the commands to execute these two queries are separate, there is a risk of incoming data to T1 getting lost in the movement.

## Takeaways
* LOCK can be used to ensure that no data is entered into T1 during the execution of the "move + truncate" action
* Transaction must be atomic, i.e. either both the insert and truncate happen, or neither does


# Database considerations 4
The regular database actions must be done on a schedule, without manual input. One possible solution is to use Spring Boot Scheduler, a @Scheduled method inside a @Component class. A related issue is that of "cold starts" in Neon: essentially the first connection after a longer downtime may take longer. 

## Takeaways
* Spring Boot Scheduler may be used
* Ensure there is timeout logic to be run if the Websocket call fails.
* Ensure frontend gives the user information in the form of "Connecting..." or similar
* Look into cron jobs. Neon may have some built-in functionality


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
***

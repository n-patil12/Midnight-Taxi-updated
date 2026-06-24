# Midnight Taxi

~~ update: "initial commit" is current message, however, original repo was private, just recopied to be public
_______________________________________________________________________________________________________________

Overview: **Midnight Taxi** is a single-player 3D narrative judgment game. The player assumes the role of a taxi driver working the night shift in a haunted city, where survival depends on keen observation and moral decision-making.

## Controls

| Action | Key |
| :--- | :--- |
| **Drive / Steer** | `W` `A` `S` `D` |
| **Interact with Customer** | `Space` (When near pedestrian) |
| **Accept Passenger** | `E` |
| **Reject Passenger** | `Q` |
| **Drop Off Passenger** | `Space` (When inside destination zone) |

---

## Gameplay Overview

In *Midnight Taxi*, the core loop involves navigating the city to find fares while managing the vehicle's integrity and the player's psychological state.

### Narrative Judgment
Players must interpret environmental cues, passenger body language, and audio distortions to decide whether to accept or reject fares. Every stop is a gamble; some passengers provide necessary income, while others accelerate the city's influence over the driver.

### The Corruption System
The game features a dynamic "Corruption" mechanic that serves as a health and sanity tracker. As corruption increases, the game world physically reacts through:
* **Time Dilation:** Global time scaling slows down movement and physics.
* **Audio Distortion:** Real-time low-pass filtering and pitch shifting create an "underwater" sensory experience.
* **Visual Sabotage:** Post-processing effects including chromatic aberration, heavy vignetting, and blur intensify as the city claims the player.

---

## How to Run

1. Download the latest build https://drive.google.com/file/d/1dpKpaGBSlnGfiQKBmzXnlfHl1ZeCvqAv/view?usp=sharing.
2. Extract the `.zip` file.
3. Execute `Midnight Taxi.exe`.



## Assignment 9 - Final Release!!!

**Changes we made**

- New UI design! Wanted to connect it to the overall design of the city and story, showing how the user and the taxi are connected and how they are affected by the bad spirits.
- Made our intro have a little bit more context! Many were confused as to why the Brian's going out there when he knows its dangerous. Well nee now have a fade in intro, triggered by the start button and complete with type writer sounds effects + font!
- Phone texts are a bit bigger to help with visability and readability for the user.
- Tweaked the getting in car animation for Brian! Now the intro feels more connected.
- Added a starting engine sound that triggers once Brian is fully in the car and the camera is now panned to the third person view of the car.
- Subtitles! Added Subtitles for each character so the user can see what they said and have more time to see if they are a bad/good customer.
- New and Improved animations! Unfortunetly many of our characters have different rigs so we had to find and import special animation for each and program them accordingly. All credits go to Aleena. Thank you Aleena!
- New and imporoved sounds! We wanted to have a sound indication of if you had picked up a bad spirit or a good customer. Each baddie has a unique list of sounds that will play once they are in the car and will continue to play until you drop them off at the location! All credits go to Niharika. Thank you Niharika!
- New and improved charcater data system! Each charcter, instead of giving 33 at drop off, will give a random number between a range that is specificed for each character. We also have functionality where if you reject the customer, you have a chance of them increasing/decreasing their payment by a random value in a predefined range as well. Each baddie will have a range between higher numbers than regular customers and have less chances of lowering the number by a lot. This helps to make the game a little more varied as you might need to pick up more than the regular amount of customers to meet the 250 dollar quota. This was implmeneted by Mina. Thank you Mina!!
- Added functionality to check the ending only when Dawn is trigger or when the user runs out of health. Our ending scene is then displayed and our credits button appears, then you can click through the game to see the credits. Afterwards, they will fade out to black and the game will reset to the start screen, allowing the user to play again!

Zip final: [https://drive.google.com/file/d/1PFh-IsVGR1AMM2WkiZ7bzq8-8Y6Zykgh/view?usp=sharing](https://drive.google.com/file/d/1dpKpaGBSlnGfiQKBmzXnlfHl1ZeCvqAv/view?usp=sharing)

Video Link: https://drive.google.com/file/d/1WGkZtq2oB5pVPuYagRGTkGhMmzAfpQ7t/view?usp=sharing

Canva Link: https://canva.link/6fyctcmxva5rm3m

Thank you for all the help and assistance during this semester! 



## ASSIGNMENT 8 - Shaders and Beta Release
**Shaders**

_Aleena_: Added in blur shader for corruption. When corruptption reached 80%, screen will become blurry via the blue shader from: https://assetstore.unity.com/packages/vfx/shaders/ultimate-10-shaders-168611. Also added in Global Volume for depth: Bloom, Vignette, Chromatic Abberation, Contrast, etc.

_Niharika_: Added in a glow effect on the arrow, allowing the arrow to be more visable and lead the user to the correct direction. (Self made shader)

_Minahil_: Added a particle shader to each active drop off zone so that the user can easily idenitify the drop off zone. Also implemneted a night sky color changing shader. Will turn the sky a lighter blue to indicate the end of shift and that it is dawn. (Self made shaders)

**Modification from Alpha Release**
- adding in more clarity for where to go via lighiting -- example: blue light in garage to tell you wear the exit the garage.
- added in captions for intro scene for those who cannot hear.
- added in more characters and variety of scripts to add more to the gameplay.
- fixed UI positioning to make it more ideal to the player in understanding.
- added in more animation for characters to give them variety and different characteristics.
- added in more sound to make the game more dynamic
- added ending credits scene to the game
- added panel for when the time runs out for the user
- added a brand new map! original map too big, shrinked it and put buildings on the edge of the map for better immmersion

Zip file: https://drive.google.com/file/d/1PvN8CGGpX4_okMnLp1lWMFEDsS89l-6C/view?usp=sharing

## ASSINGMENT 7
HELLO! This is our Assignment 7 README:

1) What was updated since Assignment 6:
  - A* algorithm was finished, but line renderer goes through 1-2 waypoints instead of multiple waypoints, so users has a hard time figuring out where their destination was.
  - Starting location is now changed to parking garage instead of end of street.
  - Starting menu was developed was to have start button and quit button
  - Added sound effects to add to eerie ambience of the game + background music
  - UI for Game HUD is functional where health and money bar are updated after picking up certain customers
  - UI For Timeer was implemented to divide up time from 12-6 am within ten minutes + Used different font
  - Animation of picking up customers
  - Animation of npcs around the city 
  - More corruption = more fog = more difficult drop off in case of picking up a spirit (Heart/health will be updated)
  - Grass at the edge of map + sidewalks
  - Two additional customers have been added to the game + their sound design

2) Feedback from Alpha Release:
  - Lighting is missing overall -> Hard to see people that can be picked up
  - Map needs elevation 
  - Better indication on where to drop people off
  - Car controller need handbrake option for better controlling 
  - Needs more stacks, game play too simple
  - Text box for when the customer is talking - for better analysis of the person (Subtitles)
  - Main menu + options menu + controls menu 
  - Mini Map for navigation
  - More traffic
  - More sound effects for crashing and AI car for immersion

2) UI Principles Added:
  - Aleena:
    1) Fixed the gamehud by positioning items based on what would make the most sense for the user to understand, made the colors and font consistent to match the design of the game
    2) Added a textbox that tells the user to “press space bar to interact” so they know what to do.
    3) Added two buttons that say E and Q + an indication of what each button represents (i.e. E = accepting customer, Q = rejecting customer)

 - Minahil:
    1) Main Title Screen was created -> Added Start + Quit Buttons with the game logo on a UI canvas so users can get the feel for the game before starting gameplay
    2) Green arrow was added to the top of the car so that user can have directional help with destination drop off (stemming from Niharika's UI principles)
    3) Added a spedometer to the bottom right corner of the screen for user to immerse themselves as the taxi driver, thus improving the experience of their game

- Niharika:
  1) Line renderer for the A* algorithm was developed to better navigate the user throughout the city and get customers to their destination (later modified by Minahil
  2) Assets (such as a cellphone) were added to the NPC's to make their animations more realistic to help with user immersion
  3) Added textures to the mechanims to mimic human appearance to the user

3) Sound Design:
  - Niharika:
    1) Chose an added background music + implemneted starting when start button is clicked

  - Aleena: 
    1) Added script for the ghosty lady (Audio when interacted with by user)
    2) Added script for sad human (first customer appeared when user enters out of the garage)

  - Minahil:
    1) Added car skidding sound effect when too much friction meets the road
    2) Engine sound effect was added to indicate user was moving through the car

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

Link to build zip file: https://drive.google.com/file/d/1qVlTNs3X39oXcJ3KVdXfHtJQxBeKdGsz/view?usp=sharing
Link to Design Document: https://docs.google.com/document/d/1VYx1W0nYc9evbvFw8LFcGs1sYduYSa9Ad0-JUU8aHmc/edit?usp=sharing

## ASSIGNMENT 6
HELLO! This is our Assignment Six README Folder!

3 physics constructs 
- Taxi (from previous iteration) - Taxi has relistic physics and imporved controlls for better user experiance.
- Ai Car - Ai cars are collidable with user car and will act as seperate beings.
- Added physics material to our garage slope in order to present user + ai cars from slipping while going into parking garage.

3 Lights
- Night time lighting for when it is midnight which will change to day light when dawn
- Headlights built into user car + AIcars (Ai cars also have brake lights)
- Traffic lights + StreetLights + Parking car garage Light

3 Mecanims:
- FSM Machine for streetlights: Controlled by each intersection, color of streetlight will 
be determined by which stop is green in the intersection checkpoints (controlled by AI) (Minahil)
- Mecanim for driver, is in idle driving pose but honks when prompted (Aleena)
- Mecanim for walking npcs. (Niharika)

3 Ai systems:
- Convai: Used to generate conversation for what the user is determining if they should pick up the customer or not (Aleena)
- Checkpoint Ai: Used to create traffic and have AI cars driving around the streets, creating obstacles and a realistic enviorment for the user (Minahil)
- UMA: Used to create random charcaters/NPC that will walk around and add to the nightly ambiance (Niharika)

The above details and characteristics contribute to the game play and design well. The conversation Ai will help the user 
determine if they want to pick up the customer or not, and our Ai can be tweaked in order to give the user more variaty in customers and interactions, making 
for an interesting game experiance. We also included the taxi AI + Npc Ai to help create obstacles in the game and a more immersive enviorment. 
The NPC generation will eventually lead to some being interactable and will be customers for the user to interact with. 

ZIP FILE: https://drive.google.com/file/d/1SQWBudCxzo-07_3zvrWzX_cmL3myePZG/view?usp=sharing

-----------------------------------------------------------------------------------------------------------------------------

ASSIGNMENT SIX README:

Here we have the design decument + the software Prototype.

Stemming from Assignment 5, the software prototype shows:
- Movemnet of the user as a taxi, which uses a line renderer to show the user where their destination is
- The A* algorithm showcased by a green line renderer at the top of the screen
- Non-playing cars that flow along with traffic lights at each intersection, which are tracked using waypoints
- A NPC just moving up and down using the Mixamo animations + movements are tracked with a spline computer
- User interacting with the customer, which the dialogue has been implemented using ConvAI

Piazza Post + Links
Team Members: Aleena Mehmood (PM), Minahil Rahimullah (LD), Niharika Patil

Link to world-readable Design Document: https://docs.google.com/document/d/1VYx1W0nYc9evbvFw8LFcGs1sYduYSa9Ad0-JUU8aHmc/edit?usp=sharing

Link to video: https://drive.google.com/file/d/1DoyEPUIzofvM3b47yNDtMW_oia2oiq7W/view?usp=sharing 

Link to Zip File (follow this git link): https://github.com/amehm/Midnight-Taxi/blob/main/AssigmnetSix_README.txt

PLEASE DO NOT DOWNLOAD THIS WHOLE REPO
We have the assignment six build in the AssignmentSix folder.
Please click on the Midnight Taxi.exe: 
- Controls - Space bar to interact with customers
- Car Controls - W(forward) S(Backward)
- Press Q or E for getting out of the Character Interaction Screen
THIS IS ASSIGNMENT FIVE README!!

Here we have the design decument + the software Prototype.

The software prototype shows:
- Movemnet of the user (car driving + camera in thrid person)
- What the user will interact with (customers that will have a button to show they are interactable)
- And what happens when the user inteacts with the customers, (user will talk with them, and get the option to pick them up or not)
- The example UI and how it will help the user keep thrack of their resources/health and allow them to make decisions based on those factors.


Piazza Post + Links
Team Members: Aleena Mehmood (PM), Minahil Rahimullah (LD), Niharika Patil

Link to world-readable Design Document: https://docs.google.com/document/d/1VYx1W0nYc9evbvFw8LFcGs1sYduYSa9Ad0-JUU8aHmc/edit?usp=sharing

Link to video: https://drive.google.com/file/d/14C-64_0WucXO5uoF6nTG6q3qNYE7ONrV/view?usp=sharing 

Link to Zip File: https://drive.google.com/file/d/1CqAVjo7dQ7hMjVT6Tmltdiiug7IlLggx/view?usp=sharing

PLEASE DO NOT DOWNLOAD THIS WHOLE REPO
We have the assignment five build in the AssignmentFive folder.
Please click on the Midnight Taxi.exe: 
- Controls - Space bar to interact with customers
- Car Controls - W(forward) S(Backward)
- Press Q or E for getting out of the Character Interaction Screen
  

THANK YOU!!! 

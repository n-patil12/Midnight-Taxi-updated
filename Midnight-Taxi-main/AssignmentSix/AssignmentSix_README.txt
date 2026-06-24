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

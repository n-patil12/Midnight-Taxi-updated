Assignment 7 README:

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

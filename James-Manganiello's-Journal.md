Week 1

This first week I talked to the rest of the group and Dr. Dobies and was able to make a group of 5. Very excited to work on a rogue-like RPG. Even building any game is exciting, but with this there are so many simple creative ideas that we can implement. We are not doing something new as far as video game genre goes but hopefully we can do something new in the genre. This week we did research and looked into different examples of rogue-like games on the internet. Meeting with Dr. Dobies was extremely helpful. We were the only group to arrange it so we ended up having a lot of one-on-group(?) time. It turns out that he already had a rogue-like game made and looking through the code gave us a great direction to start as far as organization. We also discussed many creative ideas. I am looking forward to making different AI types and fire in the game. Lots of fire. 

Week 2

This week I did a lot of research into the libtcod Python rogue-like RPG. They have a great Wiki set up and a lot of information. I downloaded the python library as well and am going through the map building process. As an end goal we would like proceduraly built maps that are randomized but also possible to complete. For now, I am starting with the basics.  The generic object system and how it is going to interact with the map is the most fundamental part of our game. So I spent quite a while reviewing how it will be implemented so we can create a timeline.

Week 3 

During this weeks' group meeting, we made substantial progress in player maneuverability. Not only did we have the '@' symbol come up and appear as the player, but we also integrated object collision. The player cannot walk through walls or enemies(work in progress). This collision detection is based off of our 'Tile' object which is the data structure representing every grid piece on our map. We hope to use this object to create elemental effects that could damage the player. Maybe an ice section or swamp section that would modify how the character moves. 

Week 4

This week was the big week for our sprint review. We had to meet a few times to decide how we were going to present and also make a finalized list of what we want as goals for our next sprint. I thought doing a live demo at the end of our presentation would be a great way to show off the foundation of our project. A big part of what we discussed as future goals was really around AI and combat. Gavin did a great job talking about a possibility in ranged combat. I also added a slide on the end for possible enemies which I thought was pretty great.

Week 5 

For this week Joe and I went more into the combat system. More specifically we looked at attachable blocks and the use of our tile datatype to create more interactive objects.

Week 6

This was a fairly light week for the project because so many of us had a lot of midterms, but we got together for a little bit to discuss player effects as something to be added in the game.

Week 7 

This week we worked a lot on the graphical user interface or GUI. This aspect was basically the inventory menu and interaction with it. This presented a little bit of an issue when trying to add as many items as possible to the inventory. We set a cap at around 10 items. The GUI also is in part the active health bar in the bottom corner of the screen. This was fairly simple except for the positioning of the health bar on the screen. 

Week 8

This was another week of Sprint Review. We mainly focused on making a powerpoint presentation and discussing our presentation. We wanted every person to speak. We were able to add in ranged weapons before the presentation. This is the lightning bolt scroll. It still wraps around corners of blocks which is strange but it does work. We got solid feedback on our work.

Week 9

Everyone had a lot of work with other classes this week so we were not able to get as much work done as we would have liked to. We did make some progress with the actually progression in the game. We want to make new levels in the game that the player can move on to, however we are having trouble with simulating the new generation of a map. The issue could be too many function calls. I also foresee an error with the positioning of the character when they reach the new level. The map will be created around them, but where do they start. It would be ideal if we could get an exit on the right hand of the map to lead to an entrance on the left side of the new map.

Week 10

This was a productive week as we finished up the main menu and inventory HUD. The inventory screen is more interactive and much easier to navigate. A feature that I am actually very excited about is the addition of the fireball ball spell. Similar to the lightning spell in its use but it has an area of effect feature that was created by using our tile object. What it does is have the same attack creature setting as the lightning, but we have tiles in a 2 block radius do damage to whatever is standing on them. 

Week 11.5 

We skipped the log from last week, because of Thanksgiving break, but we have made some real solid progress leading up to sprint review 3. We have a start menu UI system up and a save feature. The save feature was easier than expected. Super easy to just make a save state by writing all information to a file. The file will then be saved where ever the user has the game saved. Adding in new spells like the fire bomb and the disrupt work really well with the mouse click, so that's pretty exciting. As I am writing this I am also working on our group image or logo.  
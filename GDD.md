## Game Design

### Summary

Drunk Crush is a bar tending themed match 3 mobile game.  The gameplay is real time and intended on mirroring the frantic and high energy environment found in that particular service industry.  The grid doesn't behave like your typical match 3 game.

### Objective

The goal of the game is survive as long as possible and serve as many customers as possible.  

### Gameplay Mechanics

You play the game by serving customers with the bartender.  You control the bartender by making matches in the grid.  When a match is made that corresponds with a customers order, the bartender serves that customer.  If multiple customers have the same order, the customer closest to the bartender is served.  Large matches serve incrementally more customers.  The bartender will only serve one customer at a time.

### Level Design

The gameplay is broken up into two main areas, the grid and the bar.  The bar area is similar to the arcade game 'Tapper' but with only one lane.  Customers spawn offscreen left and approach the bar.  After a small random amount of time a customer will announce their order and begin to approach the bartender (fixed near right edge).  Their order will correspond with one of the drinks on the grid.
The second area of the game is the grid.  It at first appears to be a typical match-3 grid but has an unusual mechanic.  The tiles are on horizontal and vertical carousels which allow rows and columns to slide around.  The grid will have a helper and identify potential matches when a player is close to one. 

## Technical
### Scenes

* Main Menu
* Venue/ Bartender Selection
* Gameplay

### Controls/Input

The tiles on the grid can be dragged on horizontal and vertical carousels.  Only one horizontal or vertical carousel will be active at once.  When a drag ends, the grid will determine if the carousel is near a match.  If it is, it will animate to the match.  Else the carousel will animate back to its original position.

### Classes/CCBs
* Scenes
  * MainMenu
  * Gameplay
  * Transition
* Nodes/Sprites
  * Bar
  * Bartender
  * Patron
  * Grid
  * Tile
  * Recap
  * ReviveProp

## Implementation

### Completed

* Bar
  * Layout
  * Customer behavior
  * Bartender handling events, behavior
  * Game end condition

* Grid
  * Tiles Spawn
  * Carousel
  * Match Detection
  * Tile Settling/ Cascading
  * Grid Generation

* Score/ High score tracking
* Recap screen
* Incentivized Continue with Interstitial Ad

### Remaining

* Tutorial
* Pause Node

* Patron - indicator when close to game end

* Grid
  * Potential match highlighting
  * Event when large or combo matches occur

* Updated assets
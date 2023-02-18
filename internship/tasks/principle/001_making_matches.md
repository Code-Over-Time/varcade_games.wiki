# Making Matches

**Category**: Game Engine Development

**Level:** Principle

## Description

We need to add a quick play option. This is where the player can select 'Play a game' and they are put into any available game, rather than having to view a list of games and selecting their opponent themselves. If no game is available, a new game should be created.

This does not replace the current functionality, it augments it.

## Deliverable

* Updated matchmaker server that can pair players with games
	- If no game is available a new one is created
* Updated Varcade Games client that can make use of this functionality
* Updated Varcade Games client UI that allows player to select this option

## Acceptance Criteria

* Players can select quick play in multi player mode and get matched with an open game

***

## Task Tips!

* It's worth sketching out some ideas on paper about this one. There are lots of performance and data management related considerations that will need to be factored into your design.
# Replay Bot

**Category**: Game Engine Development

**Level:** Senior

## Description

Currently the Rock Paper Scissors Apocalypse game only has two types of single player AI. One type will pick a pattern and repeat it and one will pick at complete random.

We need a new more interesting bot. So we are going to create a new type of bot that mirrors the players actions. The bot will always play what ever move their opponent selected last.

So for example:

#### Round 1

* Player: Rock
* Bot: Paper   (a random selection for the first turn)

#### Round 2

* Player: Scissors
* Bot: Rock  (Takes player selection from previous round)

#### Round 3

* Player: Paper
* Bot: Scissors  (Takes player selection from previous round)

This is actually a pretty good strategy in Rock Paper Scissors in general, so we will want this strategy to be used by the opponent that comes immediately before the boss in single player mode.

## Deliverable

* New bot that replays the players own moves against them
* Updated single player mode so that the opponent before the boss uses this bot 

## Acceptance Criteria

* Second last opponent in single player mod uses the replay strategy

***

## Task Tips!

* See `RPSRandomBot` in `game_rps/game_engine/src/game_models.js` for an example of how the bots work.

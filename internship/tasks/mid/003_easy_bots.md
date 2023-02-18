# Easy Bots

**Category**: Game Engine Development

**Level:** Mid

## Description

Currently the Rock Paper Scissors Apocalypse game only has two types of single player AI. One type will pick a pattern and repeat it and one will pick at complete random (the final boss is all random - which is hard to play against).

This can be frustrating when you are trying to work on the game, because if you need to test the post-battle scene, for example, you have to actually play and win the game - which can be pretty difficult.

This task is about adding a debug bot that will always pick the same options - Rock, then paper, then scissors, over and over. So when you start Single Player mode, every opponent you face is predictable. It will allow you to easily test scene transitions, accessing the final boss, testing end credits etc...

So basically we're adding a cheat that will allow us to guarantee victory or loss, which ever we need for the tests we are doing. If you were working with a team of QA testers, you might give them a build with this bot enabled so that they can better control their tests, then a separate build with the normal AI, so that they can test that it is working too.

## Deliverable

Updated Rock, Paper, Scissors Apocalypse game client so that:

1. There is a new type of computer player
2. The new computer player always selects Rock, then Paper, then Scissors
3. This bot can be enabled with a setting
4. This bot can be enabled without changing code

## Acceptance Criteria

* Debug bots can be enabled by changing a configuration value and behave predictably in game

***

## Task Tips!

* See `RPSRandomBot` in `game_rps/game_engine/src/game_models.js` for an example of how the random bot works. Your bot implementation will be similar.
* See the `createComputerPlayer` function in  `SinglePlayerGame` in `game_rps/client/src/game_engine_interface.js`. This is where you will need to create your debug bot if the setting is enabled.
* See `SinglePlayerGame` in `game_engine_interface.js` - a settings object is passed in via the constructor. This would be a useful place to put your setting.
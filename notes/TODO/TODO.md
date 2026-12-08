Take Notes on Screen?

// TODO:
- Intro Cutscene
- W4 - W5 Transition Cutscene
- Ending Cutscene + Credits
- mac version?
- limited supply of undoes and keys regenerate them

// VISUALS:
Any button not just up to close doors
occasional leafs in the forest?

Desaturate background layer more?
- option to turn off special palettes for each world?
- option to turn off bg dirt tiles?
Cape animation on dying sprite?
Draw tree nubs on wood level from wood
Should Gear spin always one way for up and one for down? Should  they spin slower? Move slower?
Fuzzing palette on bricks different than pure black for cracks?
swooshier leaves?
make classic transitions match the old game's transtions instead of the new ones?

// FOREST LEVELS
2_4 - too hard
2_5 - too easy; introduces lava early?
2_7 - too easy
2_8 - too hard?

// FACTORY LEVELS

- level with red block bar at top, robots stepping on switches at bottom, gears in between. Crush robots to modify fall timing for gears. Robots walk on spikes as well?
- level with three colors of switches and gears that can be pushed down to press the switches?

- more levels with spikes not at bottom
- spikes where switch blocks save movement
- Sawmill level?
- Turning switches on/off to move gears under them level?
- Add Gears to Trash
- More Confusing Circular Logic
- Move Mounting Tension Earlier?
- primary colors too easy didnt need brick?
- Replace 3_8? We tweaked it so it works but is it good enough?

// FORTRESS LEVELS
- Replace 4_1
4_2 - doesn't require using robots as extra lives?
4_3 - Introduce too many concepts at once
4_4 - extra gold robots are too distracting?
- 4_5 - no need to destroy tree if you go left first?
4_7 - can complete without pushing gear into blue block if timing things on the left with the yellow switch
4_8 - does not give chase at the end

// TECH DEBT:

Sort tiebreak?
Entering a portal while flying causes you to start falling; if the portal is over ground the cape is fucked up
Press down to get off ladder when above ground?

// CRATE TODO:
Box starts falling when pushing it off the ledge before it is fully off the ledge
keep crushed walk in grid until movement finishes so crates dont fall until after movement completes?
Push sounds when pushing a block and it stops moving due to running into something? Same for player?

// WATER TODO:
- Add Player States
- Add Robot States
- Make Sure Crates Float Right, including Stacks of Crates
- Add Cape Animation for Swiming
- Add Splash Particles when Walking half submerged, entering or leaving surface

// ROBOT TODO:
- Add Swim State
- What to do about Crushed States?
- Soliders on top of soliders shouldn't move each other as carried objects?
-- Implemented but figure out if this makes sense or matches the original cadence

// FUTURE IDEAS
Power up - rope that you can throw upwards to make a ladder somewhere
Portal loops linking more than just a pair
Make gears destroy robots instead of being blocked by them
Horizontal ladders?
Crates/Bubbles with things in them
Moveable Platforms
Advanced Robots
- Move and utilize far more of the various player states than just walk, turn, and fall
Scrolling rooms
wrap-around screen movements (horizontal or vertical)
Hidden Idols buried in specific spots in many levels as an extra layer of secrets to uncover
- maybe a room that spawns idol if all robots are killed when that is hard to go out of your way to do?
- make player fall faster in non-original-controls instead of at a constant rate?

// MECHANICAL ORDER
- When is standing on switches to keep them pressed as a concept introduced?
- When is destructible switches introduced?

SOMEWHERE BELOW - Add shaping robot paths via destroying blocks? 5-6?
walking, no player interaction (3_6)
+ destroyed by switches?
+ player interaction without falling (4_1)
+ robots can fall
+ can powerfall on robots
+ robots can portal?
+ gold_robots?
+ robots carrying robots?
+ robots die to lava
+ robots don't die to spikes
- generating robots?

When is standin
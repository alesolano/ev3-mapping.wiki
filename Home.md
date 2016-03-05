Welcome to the ev3-mapping wiki!

Here we will be listing the different paradigms to accomplish each of the basic milestones exposed in the README.md file.

## Bump and map 

1. **Roaming**. The robot will drive onward until it bumps an obstacle. Then it will turn right or left randomly.
2. **Odometry**. Map from motor rotation to linear advancement of the robot using simple math algorithm.
3. **Mapping**. Each time it bumps an obstacle, save the location of the robot, obtained from *Odometry*.

OK, I know this is simple, that's why this is put the first one.

- **Advantages**: It's very simple. 
- **Drawbacks**: The *Odometry* part will be a disaster. It looks like the most uncertain method to establish the location of the robot. Not only it's odometry (so inaccurate per se), but it even bumps, which will make things impossible to get the location. 


## Grid map

The idea is to distribute the map in a grid of square cells with defined dimensions. 

1. **Roaming**. The robot will advance cell by cell until it bumps. Then it will turn in place to check if there is a free adjacent cell. The robot has to know if this cell is the left one, the right one or the back one.
2. **Odometry**. The robot will be driving onward cell by cell, so we can just count how many cells it has passed through.
3. **Mapping**. The ultrasonic sensor will be pointing to the right side of the robot, so it could check if the right cell is free or if it is occupied by an obstacle. In the last case, it will sabe the cell.

Hmmm, it might work.

- **Advantages**: It seems accurate in theory.
- **Disadvantages**: It could be difficult to code. Or maybe it takes a lot of computation for the CPU. No idea.

Dilemma of the grid size:

1. Define the dimensions of the grid (cell matrix) before.
2. Enlarge the grid, adding new cells as they are discovered.

Dilemma of the occupancy certainty:

1. Set cells with binary occupancy (empty/occupied flags).
2. Don't trust the measurements using the science of uncertainty.
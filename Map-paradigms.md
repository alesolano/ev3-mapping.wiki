Here we list the different paradigms to define a map, along with their advantages, drawbacks and possible dilemmas to solve.

## Bump and map 

1. **Exploration**. The robot will drive onward until it bumps an obstacle. Then it will turn right or left randomly.
2. **Localization**. Map from motor rotation to linear advancement of the robot using simple math algorithm.
3. **Mapping**. Each time it bumps an obstacle, save the location of the robot, obtained from *Odometry*.

OK, I know this is simple, that's why this is put the first one.

- **Advantages**: It's very simple. 
- **Drawbacks**: The *Localization* part will be a disaster. It looks like it is the most uncertain method to establish the location of the robot. Not only we are trusting in odometry (so inaccurate per se), but it even bumps, which will make impossible to establish where the robot is.


## Occupancy Grid map

The idea is to distribute the map in a grid of square cells with defined dimensions. 

1. **Exploration**. The robot will advance cell by cell until it bumps. Then it will turn in place to check if there is a free adjacent cell. The robot has to know if this cell is the left one, the right one or the back one.
2. **Localization**. The robot will be driving onward cell by cell, so we can just count how many cells it has passed through.
3. **Mapping**. The ultrasonic sensor will be pointing to the right side of the robot, so it could check if the right cell is free or if it is occupied by an obstacle. In the last case, it will sabe the cell.

Hmmm, it might work.

- **Advantages**: It seems accurate in theory. Well, it is in fact a very well documented method for building a map.
- **Disadvantages**: It could be difficult to code. Or maybe it takes a lot of computation for the CPU. No idea.

Dilemma of the grid size:

1. Define the dimensions of the grid (cell matrix) before.
2. Enlarge the grid, adding new cells as they are discovered.

Dilemma of the occupancy certainty:

1. Set cells with binary occupancy (empty/occupied flags).
2. Don't trust the measurements using the magical power of uncertainty.

**UPDATE**: I have been reading a lot about Occupancy Grid Mapping. This is definitely what we are going to implement. Within a few days I'll come with different solutions to certain new dilemmas that have just appeared.
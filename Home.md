Welcome to the ev3-mapping wiki!

Here we will be listing the different paradigms to accomplish each of the basic milestones exposed in the README.md file.

## Bump and map 

1. **Roaming**. The robot will drive onward until it bumps an obstacle. Then it will turn right or left randomly.
2. **Odometry**. Map from motor rotation to linear advancement of the robot using simple math algorithm.
3. **Mapping**. Each time it bumps an obstacle, save the location of the robot, obtained from *Odometry*.

OK, I know this is simple, that's why this is put the first one.

- **Advantages**: It's very simple. 
- **Drawbacks**: The odometry part will be a disaster. It looks like the most uncertain method to establish the location of the robot. Not only it's odometry (so inaccurate per se), but it even bumps, which will make things impossible to get the location. 
##Dilemmas

###Exploration route
These are two possible routes to accomplish the exploration of the room. I assume here that the **ultrasonic sensor is always looking to the right**, while the robot is driving forwards.
But maybe that is a crazy idea and I should put the ultrasonic sensor back to its original position, looking at the front.
####Up-Down

![](https://s31.postimg.org/8cok6lql7/up_down.png)

**Advantages**: I think it's more reliable since the robot can make predictions about when it is going to bump a wall. And using this predictions and the measurement of the actual bump, we can implement a Kalman filter to know more certainly when the robot is.

**Drawbacks**: A lot of turning, a lot of bumping.

####Spiral

![](https://s31.postimg.org/5hbgzqml7/Spiral.png)

**Advantages**: Only a few bumps. A lot of parallel driving, so the outline of the walls should be well-measured.

**Drawbacks**: Easy to get lost when the robot is driving by the center of the map. So, bad for detecting random obstacles.

###Bumper vs Color sensor

Instead of bumping to walls, maybe we can put some green papers in the corners of the map, so the robot knows when to make a turn.
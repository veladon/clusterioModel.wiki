Each server is a set size. In the test cluster, they are either 2000x2000 for Westeros, or 1000x1000 for the other servers. Each server is set up with train teleport zones 50 units wide that are adjacent to the node it will teleport to. To set up a train schedule so that the train teleports between servers, as an example to create a train to go from Westeros to Novegrad, you need to do the following:

1. On the Westeros server, create a train station called 'Station A' in the teleport zone called 'East to Novegrad'

2. On the Novegrad server, create a train station called 'Station B' in the teleport zone called 'West to Westeros'

3. Create a train in Westeros that is NOT stationed in Station A and add the 'Station A' to the train schedule using the normal Factorio way ('+ Add station' button). 

**Note:** It is important that the train is not stationed in station A as Clusterio will only teleport a train on the event when the train arrives at a station, not if a train is already in the station.

4. Select Novegrad from the "Clusterio Trainstops" window to the left of the main train schedule window:

![img1](https://user-images.githubusercontent.com/15131572/59979431-cc56d880-95df-11e9-9238-11c5fb238f80.png)

5. Double-click 'Station B': 

![img2](https://user-images.githubusercontent.com/15131572/59979441-f60fff80-95df-11e9-9569-6196f29334ea.png)

This should add the station to the train schedule like so:

![img3](https://user-images.githubusercontent.com/15131572/59979446-01fbc180-95e0-11e9-80b4-36f90be137d7.png)

**Note:** The "Circuit T=T" condition tells Clusterio to try and teleport this train to the next station in the schedule.

6. Send the train on its way!
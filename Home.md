
![](https://cdn1.bbcode0.com/uploads/2020/12/18/2c473a01961f01154b746517953121a7-full.jpg)

# pokemon challange

## What is the pokemon challenge?
The pokemon challenge is a game where agents try to catch as many pokemons as possible.
The game has 24 [0,23] scenarios of playgrounds. playgrounds are graphs on which pokemons spawns.
The agents travel on the playgrounds and catch every pokemon they meet.
The agents movement is based on algorithms that try to find the best route possible.  
![](https://cdn1.bbcode0.com/uploads/2020/12/18/4aa0d2c43e16f0b722a11edc7c8de7bd-full.png)

## How pokemon challenge is built?

### The playground
Each playground scenario is a directed graph and The length of the edges is based on The edges weight.
The graph has a collection of vertexes with a unique key, weight, and location on the map.
In addition, the graph is connected by directed edges with a source vertex to a destination vertex.

### The agents
The color of the agents is red, and each one has a unique id and cash credit.
The agent moves from each vertex in the graph by the destination of the connected edges.  
The agents can catch the pokemon if they travel in the same direction as the pokemon.
For each pokemon they catch they get credit for the value of the pokemon and the speed they are moving will grow.
They move by the shortest path to the correct position to catch the pokemon.
The agents try not to go to the same pokemon and if they see that the shortest pokemon is taken they go to the biggest pokemon on board by the shortest root.

### The pokemons
The color of the pokemon is based on the direction of the edge he is currently on.
If the direction of the pokemon edge is starting with a smaller key from the destination key the type of the pokemon is -1 and the color will be green, otherwise, the type of the pokemon is 1 and his color will be yellow.
Each pokemon has credit points for the agents to collect, each time the agents eat the pokemon another one will appear.

## How the game goes?
In each scenario, the agents have 60 seconds to catch as many pokemons as they can.
They are starting the game in the correct position to catch the pokemon with the biggest value on the board.
The agent selects the next pokemon by his distance from the current pokemon they catch, if there is more then one agent, the agents check if the pokemon is a target for other agents and try to go to the next closest pokemon.
There are times the agents can't choose the closest pokemon and they go to the biggest pokemon on the board.
The movement of the agent is by the shortest root they find to the correct position to catch the pokemon.

## The graphics

### The agents
![](https://cdn1.bbcode0.com/uploads/2020/12/18/b76e6de876dfdb9d81cbf3a387f02e6a-full.png) 
![](https://cdn1.bbcode0.com/uploads/2020/12/18/3662fba0cd286eb788c9cd1b4bed1375-full.png) 
![](https://cdn1.bbcode0.com/uploads/2020/12/18/f8673509ad10d648abec8ed1fdeb5b76-full.png) 
![](https://cdn1.bbcode0.com/uploads/2020/12/18/4c9f64e69741d57274a26d925d4b717c-full.png)

The agents that travel on the graph are red with a title mark representing their id.

![](https://cdn1.bbcode0.com/uploads/2020/12/18/b72ec7e4d9651afbfdad73d633b7d724-full.jpg)

The agents' grade depends on the sum and values of the pokemons each one catches and updates on the right corner of the graph.
The scoreboard resizes according to the number of agents that travel on the graph.

### The pokemons

![](https://cdn1.bbcode0.com/uploads/2020/12/18/df5ee25b227daef25bed3190a922ef38-full.png)
![](https://cdn1.bbcode0.com/uploads/2020/12/18/a351f9b527d278dd8368ae63e259a4d3-full.png)
![](https://cdn1.bbcode0.com/uploads/2020/12/18/8519a3d56d0bd4ac8ecbfbd574ec6add-full.png)
![](https://cdn1.bbcode0.com/uploads/2020/12/18/ff870a0c21e9c15141801b7a568a05d9-full.png)

There are two kinds of pokemons on the board, green and yellow.
The green ones are directed from the vertex with a small key to one with a bigger key, and the yellow pokemons are directed from the vertex with a big key to a smaller key.
Each pokemon has a mark with the same color that represents the value of the pokemon.

### The time

![](https://cdn1.bbcode0.com/uploads/2020/12/18/7f7bd4eb1f7ca319b328960e1c8df435-full.jpg)
  
The scenarios are running for 60 seconds and the timer counting how many seconds left for the game to end.
The timer located in the left corner and its updated for each second the game is running.      
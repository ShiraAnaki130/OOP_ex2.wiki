
![](https://cdn1.bbcode0.com/uploads/2020/12/18/2c473a01961f01154b746517953121a7-full.jpg)

# pokemon challange

## What is the pokemon challenge?
The pokemon challenge is a game where agents try to catch as many pokemons as possible.
The game has 24 scenarios of playgrounds ([0,23]). playgrounds are graphs on which pokemons spawns.
The agents travel on the playgrounds and catch every pokemon they meet.
The agents movement is based on algorithms that try to find the best route possible.  
![](https://cdn1.bbcode0.com/uploads/2020/12/18/4aa0d2c43e16f0b722a11edc7c8de7bd-full.png)

## How pokemon challenge is built?

### The playground
Each playground scenario is a directed graph and The length of the edges is based on The edges weight.
The graph has a collection of vertexes with a unique key, weight, and location on the map.
In addition, the graph is connected by directed edges with a source vertex to a destination vertex.

### The agents
The agents icon is a Pokeball, and each one has a unique id and cash credit.
The agent moves from each vertex on the graph by the destination of the connected edges.  
The agents can catch the pokemon if they travel in the same direction as the pokemon.
For each pokemon they catch they get credit for the value of the pokemon and the speed they are moving will grow.
If the agent find that their pokemon target is more then 3 eges away and they are too slow they will speedup for this target.
The agents sort the pokemons by value and choose the closest pokemon on board . 
They move by the shortest path to the correct position to catch the pokemon.
The agents try not to go to the same pokemon and set a mark for each edge that has a pokemon on it in the path they are going, and the others skip to other pokemons.

### The pokemons
there are two kinds of pokemons, friendly and hostile.
Each pokemon has credit points for the agents to collect, each time the agents eat the pokemon another one will appear.
The friendly pokemons have a direction from a small key to a bigger key and the type of the the pokemon is 1.
The hostile pokemons have a  direction from a big key to a smaller key and the type of the the pokemon is -1.

## How the game goes?
The player has to log in with an ID and choose a scenario from [0,23]. 
In each scenario, the agents have a certain amount of time to catch as many pokemons as they can.
They are starting the game in the correct position to catch the pokemon with the biggest value on the board.
The agent selects the next pokemon by his distance from the current pokemon they are about to catch, if there is more then one agent, the agents check if the pokemon is a target for other agents and try to go to the next closest pokemon.
The movement of the agent is by the shortest root they find to the correct position to catch the pokemon.

## The graphics

### The agents
![](https://cdn1.bbcode0.com/uploads/2020/12/18/b76e6de876dfdb9d81cbf3a387f02e6a-full.png) 
![](https://cdn1.bbcode0.com/uploads/2020/12/18/3662fba0cd286eb788c9cd1b4bed1375-full.png) 
![](https://cdn1.bbcode0.com/uploads/2020/12/18/f8673509ad10d648abec8ed1fdeb5b76-full.png) 
![](https://cdn1.bbcode0.com/uploads/2020/12/18/4c9f64e69741d57274a26d925d4b717c-full.png)

There are four kinds of pokeball icons that represent the agents, if there are more than four agents the icons will repeat their self
The agents that travel on the graph has title mark representing their id.

![](https://cdn1.bbcode0.com/uploads/2020/12/18/b72ec7e4d9651afbfdad73d633b7d724-full.jpg)

The agents' grade depends on the sum and values of the pokemons each one catches and updates on the right corner of the board.
The scoreboard resizes according to the number of agents that travel on the graph.

### The pokemons

#### Friendly pokemons
 The type of frendly pokemon is 1.

![](https://cdn1.bbcode0.com/uploads/2020/12/18/df5ee25b227daef25bed3190a922ef38-full.png)
psyduck is a pokemon with a smaller value then 10.

![](https://cdn1.bbcode0.com/uploads/2020/12/18/8519a3d56d0bd4ac8ecbfbd574ec6add-full.png)
charmander is a pokemon with a value from 10 and higher

#### Hostile pokemons
 The type of hostile pokemon is -1.

![](https://cdn1.bbcode0.com/uploads/2020/12/18/a351f9b527d278dd8368ae63e259a4d3-full.png)
jigglypuff is a pokemon with a smaller value then 10.

![](https://cdn1.bbcode0.com/uploads/2020/12/18/ff870a0c21e9c15141801b7a568a05d9-full.png)
Snorlax is a pokemon with a value from 10 and higher

### The log in
Each time a player wants to play, they need to log in to the server.
The window of the log in will appear and the player can enter his ID and which scenario he wants to play.
After clicking the button start this window will colse and the window of the game will appear and the game will begin.
The score of the game is saved in online server.    

![](https://cdn1.bbcode0.com/uploads/2020/12/18/ee8c32883d21308a4f91874a52b38fc0-full.jpg)

### The game information

![](https://cdn1.bbcode0.com/uploads/2020/12/18/7f7bd4eb1f7ca319b328960e1c8df435-full.jpg)
  
On the left top corner of the board the player can see which senario he chose.
The scenarios are running for a certain amount of time and the player can see the timer counting how many seconds left for the game to end.      
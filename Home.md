
![](https://media.comicbook.com/2020/08/pokemon-anniversary-logo-1233520.jpeg?auto=webp&width=600&height=314&crop=1200:628,smart)
# pokemon challange

## What is the pokemon challenge?
the pokemon challenge is a game where agents try to catch as many pokemons as possible.
the game has 24 scenarios of playgrounds. playgrounds are graphs on which pokemons spawns.
the agents travel on the playgrounds and catch every pokemon they meet.
the agents movement is based on algorithms that try to find the best route possible.  
![](https://cdn1.bbcode0.com/uploads/2020/12/13/f62f696b6b69312de98e2e432892c398-full.png)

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
each pokemon has credit points for the agents to collect, each time the agents eat the pokemon another one will appear.

 

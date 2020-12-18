# API
 the API contains the interfaces and classes of the structure of the game.

![](https://cdn1.bbcode0.com/uploads/2020/12/18/af36177e1b03e8b81a05374d544dd49f-full.png)
directed_weighted_graph is an interface that represents directed and weighted graph
The class that implements this interface in our project is DWGaph_DS.
in this class, we implement all the interfaces that are associated with a graph.
The object of DWGaph_DS can add new NodeData to the graph, get NodeData in the graph with a key, get the EdgeData connected between the source and destination keys, connect edges between source and destination keys with a weight, remove nodes and edge. 

![](https://cdn1.bbcode0.com/uploads/2020/12/18/af36177e1b03e8b81a05374d544dd49f-full.png)
node_data - represent the vertex of the graph.
The class that implements this interface in our project is NodeData and it's located in WDGraph_DS.
The object of NodeData has a unique key, weight, and geo_location.

![](https://cdn1.bbcode0.com/uploads/2020/12/18/af36177e1b03e8b81a05374d544dd49f-full.png)
edge_data - represent the data of the directed edge between the vertexes.
The class that implements this interface in our project is EdgeData and it's located in WDGraph_DS.
The object of EdgeData keeps the source and destination node_data and the weight of the edge connected between them.

![](https://cdn1.bbcode0.com/uploads/2020/12/18/af36177e1b03e8b81a05374d544dd49f-full.png)
geo_location - represent the location of a vertex by 3D point coordinates.
The class that implements this interface in our project is GeoLocation and it's located in NodeData.
The object of GeoLocation keeps 3 coordination point and has a function to calculate the distance to a given geo_location object.

![](https://cdn1.bbcode0.com/uploads/2020/12/18/af36177e1b03e8b81a05374d544dd49f-full.png)
dw_graph_algorithms - algorithm class for directed_weighted_graph.
The class that implements this interface in our project is DWGaph_Algo.
This class needs to init with a directed_weighted_graph before doing any algorithm function.
There is an inner class AlgoNodeInfo in this class that keeps the info that necessary for the algorithms include weight and parent.

> ![](https://cdn1.bbcode0.com/uploads/2020/12/18/523493b53fc2c20a507ebdb87ca0484e-full.png)
 isconnected: this function checks if the graph is fully connected. The algorithm tries to reach from starting node_data to all node_date on the graph with the BFS algorithm, we use Queue to keep the node that the algorithm will check and set a mark to not add them again to the queue after polling them, it's has a set that keeps all the node_data its poll from the Queue and compare this size with the size of the graph.
If it successes the algorithm swaps the directions of the edges and checks them again.  

> ![](https://cdn1.bbcode0.com/uploads/2020/12/18/523493b53fc2c20a507ebdb87ca0484e-full.png) 
shortestPathDist: this function accepts source and destination keys and checks the shortest distance between them.
the algorithm uses a priority queue to keep the nodes that the algorithm will check and set a mark to not add them again to the queue after polling them, the priority of the queue is the AlgoNodeInfo weight distance from the source vertex so far and looking for the destination vertex. if there is no path to the destination vertex the algorithm returns -1.

> ![](https://cdn1.bbcode0.com/uploads/2020/12/18/523493b53fc2c20a507ebdb87ca0484e-full.png)
shortestPath: this function accepts source and destination keys and checks the shortest path between them. the algorithm uses a priority queue to keep the nodes that the algorithm will check and set a mark to not add them again to the queue after polling them, the priority of the queue is the AlgoNodeInfo weight distance from the source vertex so far and looking for the destination vertex. for each vertex in the queue, the algorithm checks his directed edge distance and the closest to the source set itself as a parent in AlgoNodeInfo, after the algorithm finishes, it sorts the node_data of the parent by weight and returns a List of the path. if their no path the algorithm returns null.

> ![](https://cdn1.bbcode0.com/uploads/2020/12/18/523493b53fc2c20a507ebdb87ca0484e-full.png)
save: this function save the current grapn in json format - 
`{"Edges":[
{"src":1,
"w":2.113816467537033,
"dest":2}
,{"src":1,
"w":1.3658974357026388,
"dest":3}],
,"Nodes":[
{"pos":"0.0,0.0,0.0",
"id":1},
{"pos":"0.0,0.0,0.0",
"id":2},
{"pos":"0.0,0.0,0.0",
"id":3}]}`

> ![](https://cdn1.bbcode0.com/uploads/2020/12/18/523493b53fc2c20a507ebdb87ca0484e-full.png)
load: this function load a json file and create a graph from it.
the format- 
`{"Edges":[
{"src":1,
"w":2.113816467537033,
"dest":2}
,{"src":1,
"w":1.3658974357026388,
"dest":3}],
,"Nodes":[
{"pos":"0.0,0.0,0.0",
"id":1},
{"pos":"0.0,0.0,0.0",
"id":2},
{"pos":"0.0,0.0,0.0",
"id":3}]}`

![](https://cdn1.bbcode0.com/uploads/2020/12/18/af36177e1b03e8b81a05374d544dd49f-full.png)game_servise :
this interface we didn't need to implement only been used in the gameClient package.

# gameClient
## unit 

Part 1
***


API-

contains different classes which represents the directional weighted graph and the methods you can do on it.

***


DWGraph
***
This class implements the directional weighted graph using 2 different classes-1.node_data ,2.EdgeData.

The class uses 3 differents hashmaps to represent the graph.

HashMap<Integer, HashMap<Integer, edge_data>> edges - which holds the keys and the edges from src to dest

HashMap<Integer, node_data> nodes - which holds the keys and nodes of the graph

HashMap<Integer, HashMap<Integer, edge_data>> destEdges- which holds the keys and the edges from dest to src
| Function  | Explanation |
| ------------- | ------------- |
|   DWGraph()   |    empty constructor   |
|     DWGraph(node_data n) |   constructor with 1 node   |
|    getNode()  | returns the node by the key     |
|    hasEdge()  |returns true if 2 nodes have edge between them      |
|    getEdge()  |  returns the data of the edge    |
|     addNode() |     adds node to the graph |
|    connect()  |    connects between 2 nodes and gives value to the edge   |
|     getV() |   returns a collection representing all the nodes   |
|    getE()  |   returns a collection representing all edges of a node   |
|     removeNode() | deletes a node from the graph     |
|     nodeSize() | returns the size of vertices of the graph     |
|     edgeSize() | return the side of the edges the graph has     |
|   getMC()   |  return the amount of changes the graph had    |
|      equals()|    compare 2 graphs and checks if they are equals
  |
|      |      |
|      |      |




***
  1.node_data 
This class represents the vertices of the DWGraph 
***
 | Function  | Explanation |
| ------------- | ------------- |
|    getKey()  |   returns the key associated with this node|
|    getWeight()  |   returns the weight associated with this node   |
|    setWeight()  |     change the node's weight |
|    getInfo()  |   returns the info associated with this node   |
|    setInfo()  | change the node's info     |
|    getTag()  | returns the tag      |
|      setTag()|   changes the tag    |
|      |      |



***
2.edgeData 
This class represents the edges of the DWGraph  
***
| Function  | Explanation |
| ------------- | ------------- |
|    getSrc()  |   returns the source node of the edge|
|    getDest()  |   returns the destination node of the edge    |
|    getWeight()  |   returns the weight associated with this edge   |
|    getInfo()  |   returns the info associated with this edge   |
|    setInfo()  | change the edge info     |
|    getTag()  | returns the tag associated with this edge      |
|      setTag()|   changes the tag    |


***
DWGraph_Algo - represents a directed weighted graph algorithems

Main methods:

isConnected() - This method uses the BFS() and the ReverseCopy() - To check if the graph is really connected and it is possible to reach every node from every other node we have used the BFS algorthem to determine if all the nodes of the graph where visited which means its connected.
But because this is a directional graph  it is not enough to check if the graph is connected to we use the ReverseCopy method to reverse all the edges of the graph and than using the BFS algorithem yet again and than and only than if all the nodes were visted and their tags were changed than the graph is connected.

shortestPathDist() - This method uses the dijkstra's algorithm for finding the shortest path betweem 2 nodes in a graph.
The algorithem first changes all the weight of the nodes to POSITIVE_INFINITY and than goes through each node from the source until he reaches the dest if it possible .
While going through each node it uses a LinkedList and a comperator to check what the is minimum weight, the dest node will contain in his info the shortest path from source and the dest weight will be the the combonation of weights from the shortest path from src to dest.
 


***
| Function  | Explanation |
| ------------- | ------------- |
|   DWGraph_Algo()   |  empty constructor    |
|    init()  |    initialize the graph  |
|   copy()   |   creates a deep copy of the graph   |
|    getGraph()  |   Return the underlying graph of which this class works   |
|     isConnected() |  retruns true if and only if their is a valid path from each node to the other    |
|     shortestPathDist( |  return the shortest distance between 2 nodes     |
|   shortestPath()   | returns a list of nodes which indicates the order list of the nodes from src to dest  |
|    ReverseCopy()  |  Reverse the edges of a graph    |
|     BFS() |    an algorithm to check a graph is connected  |
|     reset() |  resets the tags of every node to -1    |
|    save()  | saves a graph to a file via Serialization     |
|     load() | loads a graph from a file via Deserialization     |



***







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



getNode()- returns the node by the key

hasEdge() - returns true if 2 nodes have edge between them

getEdge() - returns the data of the edge

addNode() - adds node to the graph

connect() - connects between 2 nodes and gives value to the edge

getV() - returns a collection representing all the nodes

getE() - returns a collection representing all edges of a node

removeNode()- deletes a node from the graph

removeEdge() - deletes an edge from the graph

nodeSize() - returns the size of vertices of the graph

edgeSize() - return the side of the edges the graph has

getMC() - return the amount of changes the graph had(add,delete nodes)

equals() - compare 2 graphs and checks if they are equals


***
  1.node_data 
This class represents the vertices of the DWGraph 
***
 
getKey()- returns the key associated with this node

getWeight() - returns the weight associated with this node

setWeight() - change the node's weight 

getInfo() - returns the info associated with this node

setInfo() - change the node's info

getTag() -  returns the tag associated with this node

setTag() - changes the tag 


***
2.edgeData 
This class represents the edges of the DWGraph  
***
getSrc() - returns the source node of the edge

getDest() - returns the destination node of the edge

getWeight() - returns the weight associated with this edge

getInfo() - returns the info associated with this edge

setInfo() -  change the edge info

getTag() - returns the tag associated with this edge

setTag() - changes the tag 
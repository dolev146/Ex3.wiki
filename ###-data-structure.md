
### data structure 

the Graph captures the data in 4 Dictionaries . 
* dictionary for the nodes  - implementing editing nodes by their id in O(1)
* dictionary for the edges  - implementing editing edges by taking the sourse and destantion of the edge, and convert it to 1 string (```src_dest```) key that gives us the edge on O(1) and 2 other dictionaries for in and out edges.


### implemented classes 

* **CNode** - Node of graph. 
* **CEdge** - Edges of graph. 
* **DiGraph**  - implementing GraphInterface 
* **GraphAlgo** - implementing GraphAlgoInterface

### Algorithms functions 
 
* center - This functions return the Node Id that in the center of the graph (relative to the rest of the vertices) and his distance.In this function we use the dijkstra algorithm to caculte the length from node to the other nodes and this help us to find the center node(vertex).
 
* tsp - This function get list of nodes(vertex) Id's and return list of nodes Id's that present the path that pass in the nodes that we get and the overall distance,also the function return "good" path and not path that pass to mach vertex and visit vertex that not necessaries .We use shortest_path function to find the best path from node to node.

* shortestPath - This function get src and dest Id and return Node list of all the Nodes Id's that in the shortest path in the same order as they show up in the path.

* Plot graph - This function search in the init graph empty nodes  and fill them with random cordinates depending on the scale :
If the graph is made from empty nodes , the scale will be automatic else, the function will find the min and max nodes in the graph to get the scaling , and combined them .
If there is only 1 node in the graph with cordinates, the other new random nodes will be around him .



## classes functions

(functions of the interfaces that not shows here is functions we didnt use because they was not relvant for this assignment or we didnt need to use them for our graph and they do nothing when using them.)
### CEdge class functions
* src
* dest
* w
* info

### CNode class functions
* id
* info 
* previous 
* length 
* rank 
* x
* y
* z


### DiGraph (implements Graph interface) class functions
* v_size
* e_size
* get_all_v
* all_in_edges_of_node
* all_out_edges_of_node()
* get_mc()
* add_edge(int node_id)
* add_node(int node_id)
* remove_node
* remove_edge

### GraphAlgo (implements GraphAlgoInterface) class functions 
* init
* get_graph
* shortest_path
* centerPoint
* TSP
* Plot graph
* save_to_json
* load_from_json
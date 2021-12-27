# **⇑ Code structure: ⇓**


[Attached is the link to the full assignment](https://github.com/benmoshe/OOP_2021/tree/main/Assignments/Ex3)

***


_DiGraph functions_:

> * v_size 
> * e_size
> * get_all_v
> * all_in_edges_of_node
> * all_out_edges_of_node
> * get_mc
> * add_edge
> * add_node
> * remove_node
> * remove_edge

_GraphAlgo functions_:

> * get_graph
> * load_from_json
> * save_to_json
> * shortest_path
> * TSP
> * centerPoint
> * plot_graph

### How we implemented our algorithms:
⇒ [Dijkstra:](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm) We created this algorithm in order to implement the next functions more efficiently. Dijkstra's algorithm is an algorithm for finding the shortest paths between nodes in a graph. Given a node ID, we iterated over all of its neighbors and found the lowest edge weight between the node and its neighbors. We then continue doing this for every node and its neighbors until we've visited them all. The function returns a list of node IDs. In the i'th place, is the ID of the node that will come before reaching i, in the shortest path from the source. It also returns a list of floats, each representing the shortest path's distance between the source and i.

⇒ [Shortest path:](https://en.wikipedia.org/wiki/Dijkstra's_algorithm) Searching for the shortest path existing between two given nodes, we run the Dijkstra function on the source. We then track the route between the source and the destination by iterating over Dijkstra's result, until reaching the destination. We also add the weights between the nodes in the path to find its length.

⇒ [TSP:](https://en.wikipedia.org/wiki/Travelling_salesman_problem) Similarly to our previous assignment, we find the shortest path between the relevant nodes and continue until we've gone through all the nodes in the graph and have reached the node we started in.

⇒ [Center point of graph:](https://en.wikipedia.org/wiki/Graph_center)Here we run Dijkstra for every node. We create a new list. In the i'th index in the list, we place the greatest distance between the node and every other node in its shortest path to it.  We do this by finding  the greatest value in the list returned by Dijkstra. We then iterate through the list and return the minimal value in it, as well as the index in which it was found, which is that node's ID.

### In order to run our code:
Download the codes to your Python coding environment. In addition, if interested, download the attached JSON files in my repository.
One must then upload the graph one is interested in using and copy its path. Create a new GraphAlgo() object and then upload the relevant JSON file using the load_from_json functions in GraphAlgo. Run the functions.

### Let's compare our project's results to our previous ones':
In our last assignment, we had to implement similar interfaces and classes, using Java.

Let's take a look at the results we had in comparison to our more recent ones in Python:


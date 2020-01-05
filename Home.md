# The maze of waze

The main purpose of this project is to show directed graphs on the screen, and execute graph-theory algorithms.

## algorithms

In this package, there is the class Graph_algo, and its interface. It consists of: 

1. constructors - one is an empty constructor, and the other's parameter is graph g.
 
2. init from file and save to file - both are the ordinary init and save, and can throw IOException.

3. isConnected, which returns true if and only if there is a valid path from every node to each. In this function, we create the transpose of a given graph. Then, we use the SCC algorithm and count how many SCC are there. If there is one, the graph is connected, and the function returns true. If there is more then one, we return flase, because that means there is a node which cannot be reached by another. 
The running time of this function is O(E+V).

5. shortestPathDist, which returns the length of the shortest path between a given source node to a given destination node. Time Complexity isn't the calssic O(E+V*log(V)) Because we don't use Min Heap DS. Instead, the time complexity is O(n^2)

6. shortestPath, which returns the the shortest path between src to dest as an ordered List of nodes. For this algorithm and the previous one we used the Dijkstra algorithm. For more information, see: https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm
We use the path that ShortestPathDist made, so this function's time is O(n^2).

7. TSP, computes a relatively short path which visit each node in the targets List. This is NOT the classical traveling salesman problem, as you can visit a node more than once, and there is no need to return to source node - just a simple path going over all nodes in the list. We simply go with the flow of the list and use Shortest Path on pair of each pair of vertices with n shuffles. Assume that the targets is a set of k vertices so: Time Complexity is about: O(k*n^3). 
if k=n: Time Complexity: O(n^4).

## dataStructures

In this package, we have the classes EdgeData and NodeData, the class DGarph and their respective interfaces. If we look at this project as a road map, the nodes are crossroads, the edges are roads and the graph is the map itself. 

The classes EdgeData and NodeData are simple classes which contais mainly getters and setters. 

### NodeData

This class's variables are the unique id of the node, its location on the graph, and for an inside use, weight, info and tag. If we look at this as a crossroad, each crossroad has a number and a location. 

This class also has a toString option and a boolean equals option. 

### EdgeData

The class's variables are the id of the source node, the id of the destination node, the weight of the edge, and for an inside use, info and tag. If we look at this as a road, the weight is the time it will take to drive from the src to the dest.

This class also has a toString option and a boolean equals option. 

### DGraph

This is the main class of this package, and it uses the NodeData and the EdgeData to create a graph, or a map. We take advantage of the fact that each node has a unique id, so we use a HashMap with their id as a key. For the edges, we use HashMap inside a HashMap, which allows us to do many things in O(1) time. 

The class consists of the following functions:

1. getters: getNode and getEdge, which runs at O(1) time.

2. AddNode: add a new node to the graph with the given node_data. Also runs at O(1) time.

3. connect: add an edge with weight w between node src to node dest. Runs at O(1) time.

4. getV: This method return a pointer (shallow copy) for the collection representing all the nodes in the graph. Runs at O(1) time.

5. getE: This method return a pointer (shallow copy) for the collection representing all the edges getting out of the given node (all the edges starting (source) at the given node). Runs at O(1) time.

6. removeNode: Delete the node (with the given ID) from the graph - and removes all edges which starts or ends at this node. This method should run in O(n), |V|=n, as all the edges should be removed.

7. removeEdge: Delete the edge from the graph. Runs at O(1) time.

8. nodeSize: return the number of vertices (nodes) in the graph.

9. edgeSize: return the number of edges (assume directional graph).

## gui

This package contains the class Graph_GUI and its test. 

### Graph_GUI

1. Constructors: this class has an empty constructor and another one that can receive a DGraph. 

2. init: initialize a window. It is a private method that is called from the constructors. If you used the empty constructor, then the window will be empty; if you called a constructor with a DGraph, it will show the graph on the screen.

The menu options:

1. file -> save to file

2. file -> open fron file

3. Option -> isConnected? 

If you click on this option, you will see a pop-up window which will tell you if the graph is strongly connected or not.

4. Options -> Shortest Path

In this option, you will need to enter the id of the source node in a pop-up window, and then the id of the destination node in another pop-up window. It will show you in the red lines the sortest path between the two nodes you entered.

5. Options -> TSP

First, you will need to enter the number of the nodes that you would like to enter. Then, enter the nodes you would like to have in the path. Just like the shortest path, it will show in red the path between all the nodes.

6. Action -> Connect

This action will connect between two existing node. If the edge already exist, this action will change the weight of the edge. 

7. Action -> add a node

This action will enable the option to add a node by clicking on the screen. If you would like to add a number of nodes, you will have to click on this option before every node.

8. Action -> add a node with coordinates

This action will add a node with the specified x and y. 










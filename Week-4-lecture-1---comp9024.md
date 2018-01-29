Keyword: minimal spanning tree/<br>
1.weighted graph<br>
![weighted-graph](https://www.cse.unsw.edu.au/~cs9024/18x1/slides/week05/Pic/flights-small.png)<br>
..cheapest way to connect all vetices?<br>
...It's a minimal spanning tree problem.<br>
..cheapest way to get from A to B?<br>
...shortest path problem<br>
`
typedef struct Edge{
   Vertex v;
   Vertex w;
   int weight;
}Edge;
`<br>
Minimal spanning Tree: the shortest, connected, acyclic tree.<br>

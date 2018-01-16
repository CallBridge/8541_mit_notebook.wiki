1.Graph<br>
A graph G = (V, E)<br>
  1.V is a set of vertices<br>
  2.E is a set of edges<br>
![graph](https://www.cse.unsw.edu.au/~cs9024/18x1/slides/week03a/Pic/graph1.png)<br>
A real example<br>
![real_exp](https://www.cse.unsw.edu.au/~cs9024/18x1/slides/week03a/Pic/ausroads.png)<br>
这个例子可以用表的形式表示(也就是可以用二维数组来表示)<br>
对于无向图，一个上三角或者下三角就足以表示所有的case了，对角线外的另一半是重复。<br>
Questions we might ask about a graph:<br>
 1.is there a way to get from item A to item B?<br>可达性<br>
 2.what is the best way to get from A to B?<br>最短路径<br>
 3.which items are connected?<br>Vertices之间的关系<br>
Graph algorithms are generally more complex than tree/list ones:<br>Graph比Tree和List复杂的原因<br>
 1.no implicit order of items<br>vertices之间没有先后顺序<br>
 2.graphs may contain cycles<br>环存在的可能性<br>
 3.concrete erpresentation is less obvious<br>构造结构更不明显<br>
 4.algorithm complexity depends on connection complexity<br>节点间相互的复杂度决定了算法的复杂度<br>
2.Graph Terminology<br>
Terminology: |V| and |E| (cardinality) normally written just as V and E.<br>
If vertice v and w are **adjacent**, edge e can be **incident** on Both v and w.
Vertices 和 edges的个数写作 V, E.<br>
A graph with V vertices has at most V(V-1)/2 edges.<br>
The ratio E/V is very considerably.这决定了graph的复杂程度，也是vertices之间的联系紧密程度<br>
 if E is closer to V2, the graph is **dense**<br>
if E is closer to V, the graph is **sparse**<br>
Example: web pages and hyperlinks<br>
这可能会影响到graph data structure的选取和对graph操作的算法选取<br>
For an edge e that connects vertices v and w<br>
v and w are adjacent   (neighbours)<br>
e is incident on both v and w<br>
Degree of a vertex v<br>
number of edges incident on e<br>
Synonyms:<br>
vertex = node,   edge = arc = link   (Note: some people use arc for directed edges)<br>
连接v,w两节点的边是两节点v,w上的incident.<br>
Degree是这个节点上的incident的个数。<br>
vertex又称为node, edge又称为arc或者link<br>
Path:A sequence of vertices where each of vertex has an edge to its prodecessor<br>
Cycle:A path where last vertex in path is same as first vertex in path.<br>
Path是联通的节点，Cycle是首尾相接的path.<br>
Connected graph 连通图<br>
there is a path from each vertex to every other vertex<br>
***if a graph is not connected, it has ≥2 connected components***<br>
Complete graph KV完全图<br>
there is an edge from each vertex to every other vertex<br>
in a complete graph, E = V(V-1)/2<br>
连通图里的每个节点都有路径可以到图中的其它任何节点<br>
完全图的每个节点都可以直接的与图中其他任何节点相连。<br>
E=V(V-1)/2<br>
Tree: connected (sub)graph with no cycles<br>
Spanning tree: tree containing all vertices<br>
Clique: complete subgraph<br>
Tree:无环连通图<br>
Spanning tree：持有所有节点的tree<br>
Clique:完全子图<br>
![graphs](https://www.cse.unsw.edu.au/~cs9024/18x1/slides/week03a/Pic/graph2.png)<br>
Graph Representation<br>
![p1](https://www.cse.unsw.edu.au/~cs9024/18x1/slides/week03a/Pic/graph-array-edges.png)<br>
Graph 分为 directed graph 和 undirected graph.<br>
这在表示中会有区别，undirected graph里，A->B和B->A是一样的，但directed graph 则不然。<br>
另一个区别是undirected graph没有self-loops但directed graph 可能有<br>
另外的一些Graph分类<br>
weighted graph<br>
边长有相关权重，一般常见于一些road map<br>
multi-graph<br>
允许vertices之间的多联系,比如有些Graph允许A->B,B->A同时存在，有些为了表示4车道允许4个edge同时存在<br>
![matrix](https://www.cse.unsw.edu.au/~cs9024/18x1/slides/week03a/Pic/adjmatrix.png)<br>
以上是graph的Adjacent Matrix表示<br>
另一种表示法是adjacent list表示<br>
![adjacent list](https://www.cse.unsw.edu.au/~cs9024/18x1/slides/week03a/Pic/adjlists.png)<br>
e.g.<br>
![question](https://cgi.cse.unsw.edu.au/~cs9024/18x1/probs/prob03a/Pic/graph3.png)<br>
Solution:<br>
![solution](https://cgi.cse.unsw.edu.au/~cs9024/18x1/probs/prob03a/Pic/graph-reps.png)![repr](https://www.cse.unsw.edu.au/~cs9024/18x1/slides/week03a/Pic/graph-array-edges-rep.png)<br>
用edge所形成的数组形式来表示<br>
3.Graph Representations<br>
4.Cost Analysis<br>
5.Adjacent Matrix Representation<br>
6.Adjacent List Representation<br>
7.Comparison of Graph Representations<br>
8.Graph ADT<br>
<br>
<br>
<br>
<br>
<br>

***<br>
Keywords:
1.connection complexity(dense/spare)<br>
dense=>time costly<br>
2.adjacent/incident<br>
3.Spanning Tree/Hamilton Path<br>
Spanning Tree shall contain all vertice as a tree.<br>
Hamilton Path shall goes through all vertices exactly once.<br>
4.Dec 11 lecture recording的2.35.00有对insert, new, delete的pseudocode的讲解，有兴趣可以highlight
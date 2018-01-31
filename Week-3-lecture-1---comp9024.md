Graph, as a ADT, represent the relationship between nodes.<br>
A notable feature is: some graph traversal can be easily over o(n^2), and some can be NP hard problem(r.g. time scheduling)<br>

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
这部分略过，初学的时候我自己简单地照着伪代码写了一遍graph ADT，也认为动笔动脑比听老师谈笑风生不知道高到哪里去了...<br>
4.Cost Analysis<br>
storage cost:o(E)这个实际上这么写我认为不行，消耗的又不是时间而是内存<br>
Cost of operations:<br>
initialisation: o(1)<br>
insertion: o(E) insert要搞明白它是不是已经存在了，所以要把当前已有的所有节点扫一遍，看有没有存在，然后insert边 <br>
deletion: o(E) delete需要扫出所有edge并且删除，因而所有的当前节点都要扫一遍<br>
5.Adjacent Matrix Representation<br>
就是一个table,通过vertex做下标。<br>
规律：<br>
undirected graph里所有vertexA到vertexA的edge都为0，并且上三角(right top)和下三角(left bottom)是重复的<br>
directed graph自身到自身不一定为0，即可以有自环，并且上三角和下三角不一定相同<br>
features and advantages：<br>
通常用二维数组表示<br>
可以表示graph,di-graph, weighted graph<br>
不大节约空间memory ineffecient<br> 
6.Adjacent List Representation<br>
还是一个链表的数组，每个下标还是代表一个vertex,但下标作为pointer指向的是这个node所指向的vertex。<br>
这样会省空间一些，但不能表示weighted graph。<br>
缺点是这样的graph，一个graph和他的同素异构体在表示上可以千差万别，实际上是一个graph<br>
<br>
7.Graph ADT<br>
Graph ADT interface graph.h<br>
<br>
// graph representation is hidden<br>
typedef struct GraphRep *Graph;<br>
<br>
// vertices denoted by integers 0..N-1<br>
typedef int Vertex;<br>
<br>
// edges are pairs of vertices (end-points)<br>
typedef struct Edge { Vertex v; Vertex w; } Edge;<br>
<br>
// operations on graphs<br>
Graph newGraph(int V);                 // new graph with V vertices<br>
void  insertEdge(Graph, Edge);<br>
void  removeEdge(Graph, Edge);<br>
bool  adjacent(Graph, Vertex, Vertex); /* is there an edge<br>
                                          between two vertices */<br>
void  freeGraph(Graph);<br>
initialise 细节：<br>
malloc graph的所需空间<br>
malloc edges的空间（pointers, 取决于vertices）<br>
calloc 一维数组空间(calloc 比 malloc多了一个初始化内存的步骤，因此int val初始值全部设为0)**这个操作是Matrix会有的**<br>
calloc 具体用法：<br>
calloc(num_of_items,sizeof_items);<br>
<br>
Adjacent List Repr<br>
typedef struct GraphRep {<br>
   Node **edges;  // array of lists<br>
   int    nV;     // #vertices<br>
   int    nE;     // #edges<br>
} GraphRep;<br>
<br>
typedef struct Node {<br>
   Vertex       v;<br>
   struct Node *next; <br>
} Node;<br>
<br>
Graph newGraph(int V) {<br>
   assert(V >= 0);<br>
   int i;<br>
<br>
   Graph g = malloc(sizeof(GraphRep));     assert(g != NULL);<br>
   g->nV = V;  g->nE = 0;<br>
<br>
   // allocate memory for array of lists<br>
   g->edges = malloc(V * sizeof(Node *));  assert(g->edges != NULL);<br>
   for (i = 0; i < V; i++)<br>
      g->edges[i] = NULL;<br>
<br>
   return g;<br>
}<br><br>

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
**minimal spanning tree**接下来的课程会讨论到，这是一个很有用的概念，可以解决一些问题<br>
比如：我要在一个区域的所有城市之间修路，怎样修可以让他们都联通道路，而修建最短的里程？<br>
另一个例子：email收发，会被分割为无数的小的数据包，在记录了地址，归属等地址信息后在世界范围内发送，一个悉尼到悉尼的邮件，也许会经过中国，美国或者印度，路径并不重要，因为绕路并不会让非常快的mail系统有显而易见的延迟，我们只关心能不能到，这也是一个spanning tree的情况<br>
Spanning forest 是non-connected graph 里的多个spanning tree的统称<br>
Hamilton Path shall goes through all vertices exactly once.<br>
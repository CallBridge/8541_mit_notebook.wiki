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
2.Properties of Graph<br>
Terminology: |V| and |E| (cardinality) normally written just as V and E.<br>
Vertices 和 edges的个数写作 V, E.<br>
A graph with V vertices has at most V(V-1)/2 edges.<br>
The ratio E/V is very considerably.这决定了graph的复杂程度，也是vertices之间的联系紧密程度<br>
 if E is closer to V2, the graph is **dense**<br>
if E is closer to V, the graph is **sparse**<br>
Example: web pages and hyperlinks<br>
这可能会影响到graph data structure的选取和对graph操作的算法选取<br>
<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>

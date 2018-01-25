Topic:Graph Algorithms(Traversal, Hamlitonian and Euler Path, Directed Graph, Reachability)<br>
***
Timetable Scheduling:<br>
Suppose there are 5 courses.<br>
 student A pick up course 1,2 and 3.<br>
 student B pick up course 1,3 and 4.<br>
 student C pick up course 1 and 5.<br>
![test](https://image.ibb.co/h2rLP6/Jan2schedule.jpg)<br>
How can I solve this problem to make sure there is no clash?<br>
This is a graph colouring problem.<br>
***
<br>
Main Part.Graph Algorithms<br>
1.Graph Traversal<br>
 1.Find a path<br>
  这种问题通常是DFS来解决，走完一个路径，根据定义可以判断这个路径是不是我们要找的这种类型的path.<br>
  `hasCycle(G):<br>
|  Input  graph G<br>
|  Output true if G has a cycle, false otherwise<br>
|<br>
|  choose any vertex v∈G<br>
|  return dfsCycleCheck(G,v)<br>
<br>
dfsCycleCheck(G,v):<br>
|  mark v as visited<br>
|  for each (v,w)∈edges(G) do<br>
|  |  if w has been visited then   // found cycle<br>
|  |     return true<br>
|  |  else if dfsCycleCheck(G,w) then<br>
|  |     return true<br>
|  end for<br>
|  return false                    // no cycle at v<br>`
<br>
 2.computing connected components<br>
功能：把component的node按component编号分类<br>
`
components(G):<br>
|  Input graph G<br>
|<br>
|  for all vertices v∈G do<br>
|     componentOf[v]=-1<br>
|  end for<br>
|  compID=0<br>
|  for all vertices v∈G do<br>
|  |  if componentOf[v]=-1 then<br>
|  |     dfsComponents(G,v,compID)<br>
|  |     compID=compID+1<br>
|  |  end if<br>
|  end for<br>
<br>
dfsComponents(G,v,id):<br>
|  componentOf[v]=id<br>
|  for all vertices w adjacent to v do<br>
|     if componentOf[w]=-1 then<br>
|        dfsComponents(G,w,id)<br>
|     end if<br>
|  end for<br>
`<br>
 3.Hamiltonian Path and Euler Path<br>
Hanmiltonian Path Problem: find a simple path connecting two vetices v,w, v,w for all vertices in graph G<br>
Such a path includes each vertex exactly once.<br>
If v = w, it's called Hamiltonian circuit.<br>
Simple to state but difficult to solve(Because it's NP-complete)<br>
现实的例子：bus routine<br>
`<br>
visited[] // array [0..nV-1] to keep track of visited vertices<br>
<br>
hasHamiltonianPath(G,src,dest):<br>
|  for all vertices v∈G do<br>
|     visited[v]=false<br>
|  end for<br>
|  return hamiltonR(G,src,dest,#vertices(G)-1)<br>
<br>
hamiltonR(G,v,dest,d):<br>
|  Input G    graph<br>
|        v    current vertex considered<br>
|        dest destination vertex<br>
|        d    distance "remaining" until path found<br>
|<br>
|  if v=dest then<br>
|     if d=0 then return true else return false<br>
|  else<br>
|  |  visited[v]=true<br>
|  |  for each (v,w)∈edges(G) ∧ visited[w] do<br>
|  |     if hamiltonR(G,w,dest,d-1) then<br>
|  |        return true<br>
|  |     end if<br>
|  |  end for<br>
|  end if<br>
|  visited[v]=false           // reset visited mark<br>
|  return false<br>
`<br>
这又是一个recursive的解法，还是用的DFS.<br>
Euler path是<br>
find a path connecting two vertices v,w in graph G<br>
such that the path includes each **edge** exactly once <br>
If v = w, then here is a Euler circuit.<br>
![Euler circuit](https://www.cse.unsw.edu.au/~cs9024/18x1/slides/week03b/Pic/euler-path-tour.png)<br>
bridges of Konigsberg <br>
作为最经典的一个Euler Path的问题，为了和面试官谈笑风生要记住，建议发言练习一下。<br>
答案是No<br>
<br>
![克里斯伯格桥](https://www.cse.unsw.edu.au/~cs9024/18x1/slides/week03b/Pic/euler-bridges.png)<br>
<br>
**A graph has Euler circuit iff it is connected and all vertices have even degree.**
 4.Directed Graphs<br>
![directed_graph](https://www.cse.unsw.edu.au/~cs9024/18x1/slides/week03b/Pic/digraph1.png)<br>
A lot of time directed graph is important because it shows dependancy.<br>
这样的有向图当然A->B和B->A是不对称的了<br>
至于Matrix和list两种repr，我想就不用多说了，3a明白了的同学应该这个不成问题，不浪费篇幅了<br>
5.Reachability<br>
Transitive Closure<br>
Given a graph G we may interested on is vertex B reachable from vertex A on graph G?<br>
实例：<br>
1.Can I complete a schedule from current state?<br>
2.is a malloc'd object being referenced by any pointer?<br>
第2个问题是一个directed graph的问题，从pointer单向指向heap中的data。<br>
如果有u, v, w三个vertex，有edge uv, vw， 那么我们可以说there is a path from u to w.<br>
data structure: a matrix of reachability values<br>
if tc[s][t] is 1, then graph is reachable from s to t.<br>
else, unreachable.<br>
`<br>
make tc[][] a copy of edges[][]<br>
for all i∈vertices(G) do<br>
   for all s∈vertices(G) do<br>
      for all t∈vertices(G) do<br>
         if tc[s][i]=1 ∧ tc[i][t]=1 then<br>
            tc[s][t]=1<br>
         end if<br>
      end for<br>
   end for<br>
end for<br>
`<br>
This is Known as [Warshall's Algorithm](https://en.wikipedia.org/wiki/Floyd%E2%80%93Warshall_algorithm)<br>
瓦希尔算法是用来找weighted graph的一阶path的length的，一阶path就是A-B-C这样的path。<br>
广义的瓦希尔算法也可以用于对graph的连通性进行判断。<br>
cost analysis: 三个for循环针对nV所以是V cube(v^3).<br>
 4.Di-graph Traversal<br>
实际上也是DFS或者BFS，但需要存edges(这和multi-graph类似)。<br>
 5.Page Rank<br>
PageRank Algorithm is Google's first algorithm.<br>
Treat all web pages as vertices on a graph: page = vertex, hyperlink = di-edge<br>
key code:<br>
`<br>
curr=random page, prev=null<br>
for a long time do<br>
|  if curr not in array ranked[] then<br>
|     rank[curr]=0<br>
|  end if<br>
|  rank[curr]=rank[curr]+1<br>
|  if random(0,100)<85 then            // with 85% chance ...<br>
|     prev=curr<br>
|     curr=choose hyperlink from curr  // ... crawl on<br>
|  else<br>
|     curr=random page                 // avoid getting stuck<br>
|     prev=null<br>
|  end if<br>
end for<br>
`<br>
random这个85%的随机选择分支，是模拟一个用户在当前页面打开一个新链接,25%是用户打开一个和当前页面完全无关的链接。<br>
[Page Rank](https://en.wikipedia.org/wiki/PageRank)<br>
1:40:00 Jan 8.<br>
Page Rank is aimed at determining a page is important or not.<br>
Firstly, regard pages as vertices and hyperlinks as di-edges between vertices, the whole web page network becomes graph therefore.<br>
Secondly, assume there is a probability of user open a new page related in current page, as 0.85, and the rest probability aimed at open new pages unrelated to current page.<br>
So we have:<br>
`<br>
curr=random page, prev=null<br>
for a long time do<br>
|  if curr not in array ranked[] then<br>
|     rank[curr]=0<br>
|  end if<br>
|  rank[curr]=rank[curr]+1<br>
|  if random(0,100)<85 then            // with 85% chance ...<br>
|     prev=curr<br>
|     curr=choose hyperlink from curr  // ... crawl on<br>
|  else<br>
|     curr=random page                 // avoid getting stuck<br>
|     prev=null<br>
|  end if<br>
end for<br>
`<br>
3.Algorithm analysis<br>
![pagerank](https://en.wikipedia.org/wiki/File:PageRanks-Example.svg)<br>
所以上文说的related page是有一个outgoing link(从currentpage指向relatedpage)的边，而unrelated page则可以是任意一个entire web中的page.<br>
上文提到的0.85的概率也可能是其他合法概率值，他是一个阻尼系数damping factor.<br>
1.rank值传导<br>
page B->page C是page B唯一的向外边，也就是说page B 的 outgoing degree = 1;<br>
So we have:<br>
`
PR(C)=PR(B)/1
`
同理<br>
`
PR(B)=PR(C)/1 + PR(D)/2 + PR(E)/3 + PR(F)/2 + [PR(...)/2]*3
`
即：每条outbound link的机会被视为均等的<br>
The PageRank computations require several passes, called "iterations", through the collection to adjust approximate PageRank values to more closely reflect the theoretical true value.<br>
取值的多次传导，其传导次数叫做iterations，让pagerank更接近于真实情况.<br>
在这样传导下，我们还需要考虑damping factor<br>
2.damping factor<br>
参考damping factor在Wikipedia的两个formula.<br>
两个公式是一个公式，只不过前者是概率表达，后者是每个page初始值看做1的表达.<br>
着重参考wikipedia的computation->iterative

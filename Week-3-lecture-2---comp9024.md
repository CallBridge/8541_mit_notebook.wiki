Topic:Graph Algorithms(Traversal, Hamlitonian and Euler Path, Directed Graph, Reachability)<br>
1.Graph ADT(Adjacent Matrix)<br>
Adjacent Matrix 的数据结构就是一个 2 dimensional Array.<br>
父Array就是Array of pointers，指向一个个一维数组。<br>
![graphRep](https://www.cse.unsw.edu.au/~cs9024/18x1/slides/week03a/Pic/graphRep3.png)<br>
ADT Data structure:<br>
`typedef struct GraphRep {<br>
   Node **edges;  // array of lists<br>
   int    nV;     // #vertices<br>
   int    nE;     // #edges<br>
} GraphRep;<br>

typedef struct Node {<br>
   Vertex       v;<br>
   struct Node *next; <br>
} Node;`<br>
 先分配Graph的内存，再分配edges二位数组的内存（如annotations所示,array of lists），再对二维数组内存空间的每一个一维数组进行内存分配<br>
 calloc()函数<br>
calloc() zero-initializes the buffer, while malloc() leaves the memory uninitialized.<br>
calloc() indeed touch the memory.<br>
总结一下：malloc只开辟内存空间不initialize内存所以快一点，calloc会初始化<br>
** calloc(size_t nelems, size_t nbytes)**<br>
2.Graph Algorithms<br>

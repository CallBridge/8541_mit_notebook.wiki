Topic: Abstract Data Objects and Types - 抽象数据对象和数据类型
1.Abstract Data Type
Data type 是 1.取值集合2.取值集合的操作集合
解析：取值集合是说一个Data type包含一个或多个value
      取值集合的操作集合是说Data type可以包含一个对自身取值集合的操作
      比方说Stack的pop和push，LinkedList的next，doubleLinkedList的previous和next
ADT interface 提供了1.用户视角的一个data type2.所有操作的prototype3.语义学上的操作（通过document）4.ADT和它的使用的一个“合同”
解析：interface是一个面向对象里的抽象概念，是一种抽象的类，比方说可以有一个interface是{黑色，实心}，这样的interface可以被黑人继承，也
      可以被黑巧克力继承。
      而ADT interface就简单很多了，因为ADT在大多数情况下只会继承一个专属于他的ADT interface，这个interface也通常不会被多个ADT使用。
      对于interface我们在工程上一般有接口文档，因为它的具体实现不是人们所关心的，人们在调用(invoke)和实现时只需要根据具体的描述和少数的
      实例(testcase)就可以实现。
      除了继承，interface的另一个重要性质是“封装”。即在外部看不到interface的内部实现，人们只能够知道这个函数的功能，而不能知道他的具体的实现用了哪些变量，如何调用内存等细节。
2.Collections
常规的ADTs1.由一个取值集合组成2.数据集合里的每一个item可以是一个简单数据类型，也可以是另一个ADT3.这些items通常有一个唯一标识符
解析： 比方说LinkedList，他的每一个数据类型是一个Node，而Node的数据类型可以是int，也可以是char[]等，所以说ADT之间可以嵌套，但不能相
       互嵌套。
3.ADT和ADO
ADT = Abstract Data Type
ADO = Abstract Data Object
他们的区别在于：ADT的每一次init创建一个新的client，而ADO则不然，始终在使用一个client
这类似于面向对象程序设计中的工厂模式(Factory Pattern)和单例模式(singleton pattern)的区别。
在实现上，ADT会创建多个“对象”（分配多组内存空间），而ADO则不会。
ADO通常可以用static数据类型来进行处理，所有的操作也不必传入client参数，因为它只有一个object嘛。
而由于static的数据类型的item不能用动态的ADT，而item的数据类型一定是ADT不是ADO（试想一个list里的node，你赋值一次，上一次的值就被顶掉了，这list还能用吗），ADO的使用其实是有局限的，故此面向对象里的单例模式实际上也是对ADT的封装而已。
ADO的实际应用相对少了很多。
4.Stack
Stack是一个LIFO的数据结构，也就是Last In, First out(最后进入的item最先出去)
Stack在IT界常被使用，比如bracket matching，就是通过“压栈法”来做到的。
比如数据的反转，一种o(n)的操作就是通过stack和queue的“相互倾倒”来实现的，当然，一切大量使用ADT的方法都是空间换时间的方法。
5.Complier
compiler编译器，它的作用是把源码转化为可执行文件。
这个“可执行文件”通常是机器码(machine code)或者字节码(byte code)。
Gnu C compiler(gcc)
1.支持source-to-source转换（预编译）
2.source code -> object code(汇编代码) -> target executable code（可执行文件）
基本命令： gcc -c Stack.c ---得到了Stack.o
          gcc -c bracket.c ---得到了bracket.o
          gcc test.c -o test ---一步到位，从source code得到了名为test的可执行文件
          gcc -Wall -Werror test.c -o test
          可能是最严格的编译，-Wall使gcc根据ANSI C的标准产生尽可能多的warning，-Werror会使所有的warning被当做错误处理

6.make/makefiles
很多时候我们并不是写单个文件，而是再写一个程序。
程序由很多moudle组成，我们需要把它们打包编译。
make由makefile里设置的dependencies所决定，这也是一套规则
makefile总体需要：
target: source1 source2 ...
        commands to build target from sources
e.g.
game: main.o graphics.o world.o
     gcc -o game main.o graphics.o world.o
7.pointer
   numeral system
8.memory
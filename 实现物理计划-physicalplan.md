## 定义物理计划
### 查询编译预览:  

1. 分析，建立查询的分析树
2. 查询重写，分析树被转化为出事查询计划，这种查询计划通常是查询的代数表达式。然后初始查询计划被转化为一个预期所需要的执行时间较小的等价的计划。（关系代数的优化)
3. 物理计划生成，通过为 2. 中抽象的查询计划，既通常所谓**逻辑查询计划**的每一个操作符选择实现算法并选择这些操作符的执行顺序，逻辑计划被转化为**物理查询计划**。与分析结果和逻辑计划一样，物理计划用表达式树来表示。物理计划还包含了许多细节，如被查询的计划是怎样被访问的，以及一个关系何时或是是否应当被排序

2和3部分常被成为**查询优化器**。  

![](https://github.com/youngsamwei/DongmenDB/blob/master/doc/image/physicalplan-query-optimizer.png?raw=true)

example:  

select sno,sname from student,sc where student.sage>19 join sc on sc.sno=student.sno
```
        //1.                      //2.条件下移
        project                    project
           |                         |
    student.sage>19   ==>          join
           |                        / \
         join         student.sage>19 sc
          /\                      |
   student  sc                 student


    //3.物理查询树
                physical_scan_project
                        |
            physical_scan_join_nest_loop
                    /      \
    physical_scan_select  physical_scan_table
            |
    physical_scan_table   

```


## 表扫描 table scan

我们一个物理查询计划中可以做的**最基本**的事情是读一个关系 R 的整个内容。扫描的时候会进行各种关系代数的运算，例如选择关系的实现，就是基于全表扫描，逐条扫描之后，假如满足选择关系，则返回；否则就继续扫描

physicalplan代表了物理计划，而物理计划包含了关系代数、更新操作、删除操作、插入操作、扫描操作的物理实现，所以physicalscan是包含在physicalplan中的。但是前面说到物理查询计划中可能最基本的操作就是读一个关系 R 的所有内容，所以说physicalscan几乎是physicalplan中的所有操作的基础。所以先从物理扫描说起。    

在进行表扫描的时候，可能会有选择、连接、投影等操作的实现，但是全表扫描、带选择的扫描、带投影的扫描、带连接的扫描都会有相同的功能，比如说：带选择的扫描需要有一个setInt写到数据库里面，全表扫描也需要有一个setInt写数据库。在 C++ 中可以利用多态来实现这个功能，创建一个表扫描的父类，然后分别继承出选择、连接、投影等扫描的子类，然后使用虚函数或者函数重载实现同一函数名在不同类中的不同行为。但是 c 语言中没有类、多态的概念，因此函数指针就派上了用场。   

函数指针，顾名思义，就是指向函数的指针。因此只需要在结构体中，将函数指针指向不同的函数就可以实现调用同一函数名而进行不同行为了。 例如physical_scan_project.c中的physcial_scan_project_init_scan 与physical_scan_select.c中的physical_scan_select_init_scan 对传入的physical_scan结构体中的函数指针分别进行赋值，指向了不同的函数，但是调用的时候，用的却是同一函数名（实质上是函数指针名称一样，但函数指针指向的函数不一样）。  

## 嵌套循环 nest loop
嵌套循环系列中最简单的形式是其中的循环是对所涉及关系的各个元组来尽心。在这个我们称为**基于元组的嵌套循环连接算法**中，我们将计算连接R(X,Y) ![](http://mathurl.com/ycgmk3hy.png) S(Y,Z)
```
for S 中的每个元组 s DO
    for R 中的每个元组 r DO
        if r与s连接形成元组 t THEN
            output t;

```

## 投影 project
主要是将select语句后面的字段加入到一个arraylist中，这样在查询的时候只需要针对需要的列输出结果即可

## 选择 select
select 选择的实现基于表扫描，逐条遍历所有记录，使用physical_scan_evaluate_expression计算表达式的值，判断当前记录是否满足选择条件，如果满足，返回1；否则记录迭代下一条记录，直到找到满足条件的记录；否则就是没有满足条件的记录，返回0   

## 排序合并连接
### 简单的排序连接
已知将要连接的关系R(X,Y)和S(Y,Z),并且已知有M块内存用作缓冲区，我们按照下面步骤：
1. 用Y作为排序关键字，使用两阶段多路合并排序算法（或者其他排序？）对R进行排序。  
2. 类似地对S做排序   
3. 归并排好序的R和S，我们仅用两个缓冲区，一个给R的当前块，另一个给S的当前块。重复执行下面步骤:   
    1. 在当前R和S的块的前端查找连接属性Y的最小值y   
    2. 如果y在另一个关系的前部没有出现，那么删除具有排序关键字y的元组。   
    3. 否则，找出两个关系中具有排序关键字y的所有元组。如果需要，从排序的R和/或S中读取块，知道我们确定每一个关系中都不再有y的副本。最多可以用M个缓冲区来做这件事情。   
    4. 输出通过连接R和S中具有共同的Y-值y的元组所能形成的所有元组   
    5. 如果一个关系在内存已没有未考虑的元组，就重新加载为那个关系而设的缓冲区。   

## 索引连接
对于R(X,Y) ![](http://mathurl.com/ycgmk3hy.png) S(Y,Z) 那么计算这个连接的一种方式就是检查R的每一个块，并在每一个块中考虑每一个元组t。令 ![](http://mathurl.com/y72mru9q.png) 是 t 的对应于属性Y的部分。使用索引来找S中所有在Y-部分上具有![](http://mathurl.com/y72mru9q.png)的元组。这些恰好是S中与R的元组t连接的元组，因此我们输出这些元组中每一个与t的连接。


## 哈希连接
为了使用基于R(X,Y) ![](http://mathurl.com/ycgmk3hy.png) S(Y,Z)，我们分别把R和S中的元组哈希到M-1个桶中，总共是2(M-1)个桶，分别是![](http://mathurl.com/y9nd4a6q.png),![](http://mathurl.com/render.cgi?%5C%28R_2%5C%29%5Cnocache),![](http://mathurl.com/ybc9cq9c.png)....![](http://mathurl.com/ya2bn292.png)和![](http://mathurl.com/yd5sjpyx.png)。我们必须使用连接属性Y做散列关键字。这样我们就能确定，如果R与S的元组能够连接，那么它们必然出现在具有某个i值的对应的桶![](http://mathurl.com/ya52t8x5.png)和![](http://mathurl.com/y8z3rwr8.png)中，所有对应桶对的一个一趟连接最后完成这个我们称为哈希连接的算法

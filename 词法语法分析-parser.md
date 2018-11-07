## 词法分析器 tokenizer

## 语法分析器 parser

## 语句解析 statement

## 表达式解析 expression

### 有关表达式的知识

**表示式**亦称**表达式**、**运算式**或数学表达式，在数学领域中是一些符号依据上下文的规则，有限而定义良好的组合。数学符号可用于标定数字（常量）、变量、操作、函数、括号、标点符号和分组，帮助确定操作顺序以及有其它考量的逻辑语法。

所谓良定义的组合，简单说来，就是按类似以下这样的规则推导而出的组合。这是一组迷你的表达式推导规则，能推导出整数四则运算的表达式：

```BNF
<expr>    ::= <expr> + <term>   ; 一个表达式可以是一个表达式与一个项用加号连接
          |   <expr> - <term>   ; ……或是用减号连接
          |   <term>            ; 或者就是一个项
<term>    ::= <term> * <factor> ; 一个项可以是一个项与一个因子用乘号连接
          |   <term> / <factor> ; ……或是用除号连接
          |   <factor>          ; 或者就是一个因子
<factor>  ::= (<expr>)          ; 一个因子可以是一个用括号包起的表达式
          |   ['-'] <integer>   ; 或是一个（可负）整数
```

例如，字符组合`-12 * (3 + 4)`就是在这一系列规则下的一个表达式，因为我们可以籍由以下过程将其推导出来：

```BN
<expr> ::= <term>
       ::= <term> * <factor>
       ::= <term> * (<expr>)
       ::= <term> * (<expr> + <term>)
       ::= <term> * (<expr> + <factor>)
       ::= <term> * (<expr> + <integer>(4)) ; 到了 integer(4) 就停下了
       ::= <term> * (<term> + 4)            ; 我们称这样的不可再分的单位为终结符（terminal）
       ::= <term> * (<factor> + 4)
       ::= <term> * (<integer>(3) + 4)
       ::= <term> * (3 + 4)
       ::= <factor> * (3 + 4)
       ::= -<integer>(12) * (3 + 4)
       ::= -12 * (3 + 4)
```

expression 模块的任务就是负责解析表达式，并在此过程中将其转化为内置数据结构 Expression。

### 表达式数据结构和方法说明

表达式解析的数据结构的定义和方法的声明在 expression.h 中，方法的实现在 expression.c 中。

#### 数据结构定义

1. **表达式**的存储方式如下：

   ```c
   typedef struct Expression_ {
       /*当term不为空时，表示是term*/
       TokenType opType; //运算符类型
       TermExpr *term;   //终结符
       /*如果出现在select子句中，则可以有别名*/
       char *alias; //别名
       /*按链表顺序存操作数*/
       Expression *nextexpr; //存储下一个操作数地址
   } Expression;
   ```

   一个例子说明其存储方式：

   ![ExpressionExample](https://github.com/youngsamwei/DongmenDB/blob/master/doc/image/expression-example.png?raw=true)


2. **终结符**就是表达式中不可再被分别的基本元素，可分为 6 种类型：

   ```c
   typedef enum {
   TERM_UNKNOWN = 0, // 未知字符
       TERM_LITERAL, // 字面量、常量,如1
       TERM_ID,      // 标识符
       TERM_NULL,    // NULL
       TERM_COLREF,  // 字段变量,如student.sno
       TERM_FUNC     // 函数
   } TermType;
   ```

   其中函数类型又分以下几种：

   ```c
   typedef enum {
       FUNC_MAX,    //返回某列的最大值
       FUNC_MIN,    //返回某列的最小值
       FUNC_COUNT,  //返回某列的行数
       FUNC_AVG,	 //返回某列的平均值
       FUNC_SUM 	 //返回某列的总和
   } FuncType;
   ```

3. 表达式中的各种运算符具有不同的结合性，结合性类型如下：

   ```c
   typedef enum {
       left2right, //左到右
       right2left	//右到左
   } associativity;
   ```

   运算符的各种属性（操作数，入栈优先级，出栈优先级，结合性，运算符编号）存放在 operators[]数组中

#### 主要方法说明

1. 表达式操作

   - `Expression *newExpression(TokenType type, Expression *nextexpr);`
     创建一个表达式结构体，并为其分配空间、初始化赋值
   - `Expression *concatExpression(Expression *expr0, Expression *expr1);`
     合并两个后缀表达式
   - `Expression *expression_print(Expression *expr, char *desc);`
     输出中序表达式

2. 表达式解析

   - `Expression *parseExpressionRD(ParserT *parser);`
     入口函数，使用递归下降法解析表达式，将表达式解析为内建类型 Expression
   - `Expression *parseRead*****(ParserT *parser);`
     其中`*****`表示BooleanComparison、BooleanEquality、Power、Term、Expr等等，解析 SQL 语句中内置函数

3. 表达式内部操作

   - `int printTermExpression(char *exprs, TermExpr *term);`
     从后序表达式产生中序表达式字符串
   - `const char *getOperatorDesc(TokenType type);`
     表达式中 opType 是运算类型，是 TokenType 类型，通过传入该参数，返回相应的运算符

   - `TermExpr *newTermExpr();`
     创建一个后序表达式类型，并为其分配空间、初始化赋值
   - `int expression_free(Expression *expr);`
     释放表达式占用的资源
   - `int expression_free_list(arraylist *exprlist);`
     释放表达式列表占用的资源

4. 操作表达式列表的实用函数

   - `char *getExpressionNamesTitle(arraylist *fields);`
     将一个 Expression 的 arraylist 中的所有内容用`\t`连接成字符串并返回
     主要用于 select 查询字段的输出
   - `int expression_print_list(arraylist *exprlist);`
     输出表达式列表

### 表达式解析原理

表达式解析主要使用递归下降分析法，解析步骤根据运算符的优先级来确定，同时会将原先的中序表达式转换为后序表达式。

#### 运算符的优先级

| 优先级组 | 类型       | 运算符                          |
| -------- | ---------- | ------------------------------- |
| 4        | 单目运算符 | `+`, `-`; `not`                 |
| 3        | 算术运算符 | `*`, `\`; `+`, `-`              |
| 2        | 比较运算符 | `>`, `<`, `>=`, `<=`; `=`, `!=` |
| 1        | 逻辑运算符 | `and`；`or`                     |

即最外层解析逻辑表达式，然后依次解析比较表达式、算术表达式、终结符表达式、指数表达式、单目运算表达式、括号内的表达式、函数，逐层解析直到表达式不可分解为止。同时解析过程中会把表达式解析为后序表达式,会把两个运算对象放在前面，运算符放到后面。

#### 在 expression.c 中递归下降的解析流程

```
解析or左右两侧的表达式，先解析左侧 and表达式，再解析右侧 and 表达式
                            |
解析and左右两侧的表达式，先解析左侧 = 表达式 ，再解析右侧 = 表达式
                            |
解析 = 表达式，先解析左侧比较表达式，在比较右侧比较表达式
                            |
解析比较表达式，先解析左侧算数表达式，再解析右侧算数表达式
                            |
解析算数表达式，如果算数表达式(加减乘除，乘方，内置函数sqrt等）中有括号，需要解析括号内的表达式（解析表达式又从第一层开始)
```

#### 举例说明

`a - b * (c - (d + e)) > f.x or 1+4<45 and 1+2=3`

1. 首先从第一层进入开始解析,需要解析 or 左侧 and 表达式
2. 在第二层解析 and 之前，需要解析 and 左侧的=表达式
3. 在第三层解析=表达式之前，需要解析左侧比较表达式
4. 在第四层解析比较表达式之前，需要解析比较左侧的算数表达式
5. 那么首先就解析`(d+e)`中的`d+e`,得到`de+`,之后 `(c - (d + e))`变为 `(c - de+)` （第 5 层，解析括号内的表达式和加号）
6. 解析 `(c - de+)` 内的 `c - de+`,得到 `cde+-`，表达式变为 `a - b * cde+- > f.x or 1+4<45 and 1+2=3`（第 5 层,解析括号内的表达式和减号）
7. 解析 `b*cde+-` ,得到 `bcde+-*`,表达式变为`a - bcde+-* > f.x or 1+4<45 and 1+2=3`(第五层，解析乘法)
8. 解析 `a - bcde+-*`,得到`abcde+-*-`,表达式变为 `abcde+-*- > f.x or 1+4<45 and 1+2=3`
9. 从第五层返回第四层，解析比较表达式的右侧算数表达式，获得 f.x,表达式变为`(abcde+-*-)f.x> or 1+4<45 and 1+2=3` （第四层，解析右侧算数表达式）
10. 从第四层返回第三层，解析=右侧表达式，（实际上没有=）直接返回上一层
11. 从第三层返回第二层，解析 and 右侧表达式(实际上没有 and)，直接返回上一层
12. 从第二层返回第一层，解析 or 右侧 and 表达式,下降到第二层，显而易见 or 右侧的 and 表达式是 `1+4<45 and 1+2=3`,变形后为 `(1 4 + 45 <) (1 2 + 3= )and`(算数表达式和等号表达式解析省略)
13. 从第二层返回 or 右侧表达式 `(1 4 + 45 <) (1 2 + 3= )and`，与左侧表达式 `(abcde+-*-)f.x>` 结合，变为 `[(abcde+-*-)f.x> ] or [(1 4 + 45 <) (1 2 + 3= )and ]`

最后结果 [(abcde+-*-)f.x> ] or [(1 4 + 45 <) (1 2 + 3= )and ]  
转换成中缀表达式加括号之后： (((a - (b \* (c - (d + e)))) >

### 文法参考

可能不对

```bnf
<Expression> ::= <BooleanOr>
<BooleanOr>  ::= <BooleanAnd> {or <BooleanAnd>}
<BooleanAnd> ::= <BooleanEquality> {or <BooleanEquality>}
<BooleanEquality> ::= <BooleanComparison> {!= <BooleanComparison>}
                                          { = <BooleanComparison>}
<BooleanComparison> ::= <Expr> {>= <Expr>} {<= <Expr>}
                               {>  <Expr>} {<  <Expr>}
<Expr> ::= <Term> {+ <Term>} {- <Term>}
<Term> ::= <Power> {* <Power>} {/ <Power>}
<Power> ::= <Unary> [^ <Power>]
<Unary> ::= [-][+][not]<Paren>
<Paren> ::= <Builtin> | (<BooleanOr>)
<Builtin> ::= <word>([Argument]{,Argument})
            | <id>[.<id>] ; sno
            | <id>.*      ; student.*
            | <id>        ; student.sno
            | *
            | <iteral>
<iteral> ::= <float> | <decimal> | <exp_float> | <int> | <string> | <char> | ...
```


## 词法分析器 tokenizer

## 语法分析器 parser

## 语句解析 statement

## 表达式解析 expression
### 一、表达式数据结构和方法说明
##### 表达式解析的数据结构的定义和方法的声明在expression.h中，方法的实现在expression.c中。
##### 1. 终结符意义就是表达式中不可再被分别的基本元素，终结符类型如下：
```
typedef enum {
TERM_UNKNOWN = 0, //未知字符
    TERM_LITERAL, //字面量、常量,如1
    TERM_ID,    //标识符
    TERM_NULL, //NULL
    TERM_COLREF, //字段变量,如student.sno
    TERM_FUNC //函数
} TermType; 
```
##### 2. SQL表达式支持函数，类型如下：
```
typedef enum {
    FUNC_MAX,    //返回某列的最大值
    FUNC_MIN,    //返回某列的最小值
    FUNC_COUNT,    //返回某列的行数
    FUNC_AVG,	//返回某列的平均值
    FUNC_SUM 	//返回某列的总和
} FuncType;
```
##### 3. 表达式中的各种运算符具有不同的结合性，结合性类型如下：
```
typedef enum {
    left2right, //左到右
    right2left	 //右到左
} associativity;
```
运算符的各种属性（操作数，入栈优先级，出栈优先级，结合性，运算符编号
）存放在operators[]数组中；
##### 4. 存储终结符的数据结构
```
typedef struct TermExpr_ {
    TermType t;
    union {
        char *id; //标识符
        Literal_t *val; //常量
        ColumnReference_t *ref; //字段变量
        Func f; //函数
    };
} TermExpr;
```
该结构体存储终结符类型及其值；
##### 5. 存储表达式的数据结构
```
typedef struct Expression_ {
    /*当term不为空时，表示是term*/
    TokenType opType;  //运算符类型
    TermExpr *term; //终结符
    /*如果出现在select子句中，则可以有别名*/
    char *alias; //别名
    /*按链表顺序存操作数*/
    Expression *nextexpr; //存储下一个操作数地址
} Expression;
```
##### 6. 主要有以下方法
- Expression *parseExpressionRD(ParserT *parser);
入口函数使用递归下降法解析表达式，将表达式解析为内建类型Expression

- Expression *concatExpression(Expression *expr0, Expression *expr1);
合并两个后缀表达式

- Expression *parseReadBuiltin(ParserT *parser);
解析SQL语句中内置函数

- Expression *parseReadArgument(ParserT *parser);
解析函数的参数列表，与上一个函数配套使用

- Expression *parseReadParen(ParserT *parser);
解析括号内的表达式

- Expression *parseReadUnary(ParserT *parser);
解析单目运算表达式

- Expression *parseReadPower(ParserT *parser);
解析指数表达式

- xpression *parseReadTerm(ParserT *parser); 
解析终结符表达式

- Expression *parseReadExpr(ParserT *parser);
解析算术表达式

- Expression *parseReadBooleanComparison(ParserT *parser);
解析比较表达式

- Expression *parseReadBooleanEquality(ParserT *parser);
解析等比较表达式

- Expression *parseReadBooleanAnd(ParserT *parser);
解析and比较表达式
- Expression *parseReadBooleanOr(ParserT *parser);
解析or比较表达式

- int printTermExpression(char *exprs, TermExpr *term);
从后序表达式产生中序表达式字符串，需要多次调用

- const char *getOperatorDesc(TokenType type);
表达式中opType是运算类型，是TokenType类型，通过传入该参数，返回相应的运算符 

- Expression *newExpression(TokenType type, Expression *nextexpr);
创建一个表达式结构体，并为其分配空间、初始化赋值

- TermExpr *newTermExpr();
创建一个后序表达式类型，并为其分配空间、初始化赋值

- char *getExpressionNamesTitle(arraylist *fields);
将一个Expression的arraylist中的所有内容用`\t`连接成字符串并返回   
主要用于select查询字段的输出

- int expression_free(Expression *expr);
释放表达式占用的资源（为空）

- int expression_free_list(arraylist *exprlist);
释放表达式列表占用的资源(为空)

- Expression *expression_print(Expression *expr, char *desc);
输出中序表达式

- int expression_print_list(arraylist *exprlist);
输出表达式列表

### 二、表达式解析原理
##### 表达式解析主要使用递归下降分析法，解析步骤根据运算符的优先级来确定，同时会将原先的中序表达式转换为后序表达式。
##### 1. 运算符的优先级如下（优先级逐渐降低）
**(1)（单目运算符） +（正）、-（负）**  
**(2)（算术运算符）+（加）、―（减）、\*（乘）、\\（除）**    
**(3)（比较运算符）>（大于）、<（小于）、= （等于）、>=（大于等于）、<=（小于等于）、!=（不等于）**     
**(4)（逻辑运算符）AND（与）、OR（或）、NOT（非）** 

**即最外层解析逻辑表达式，然后依次解析比较表达式、算术表达式、终结符表达式、指数表达式、单目运算表达式、括号内的表达式、函数，逐层解析直到表达式不可分解为止。同时解析过程中会把表达式解析为后序表达式,会把两个运算对象放在前面，运算符放到后面**
##### 2. 在expression.c中递归下降的解析流程
```
解析or左右两侧的表达式，先解析左侧 and表达式，在解析右侧 and 表达式
                            |
解析and左右两侧的表达式，先解析左侧 = 表达式 ，再解析右侧 = 表达式
                            |
解析 = 表达式，先解析左侧比较表达式，在比较右侧比较表达式
                            |
解析比较表达式，先解析左侧算数表达式，再解析右侧算数表达式
                            |
解析算数表达式，如果算数表达式(加减乘除，乘方，内置函数sqrt等）中有括号，需要解析括号内的表达式（解析表达式又从第一层开始)
```
##### 3. 举例说明
`a - b * (c - (d + e)) > f.x or 1+4<45 and 1+2=3`  
1. 首先从第一层进入开始解析,需要解析or左侧and表达式  
2. 在第二层解析and之前，需要解析and左侧的=表达式   
3. 在第三层解析=表达式之前，需要解析左侧比较表达式   
4. 在第四层解析比较表达式之前，需要解析比较左侧的算数表达式   
5. 那么首先就解析`(d+e)`中的`d+e`,得到`de+`,之后 `(c - (d + e))`变为 `(c - de+)` （第5层，解析括号内的表达式和加号）   
6. 解析  `(c - de+)` 内的 `c - de+`,得到 `cde+-`，表达式变为 `a - b * cde+- > f.x or 1+4<45 and 1+2=3`（第5层,解析括号内的表达式和减号）  
7. 解析 `b*cde+-` ,得到 `bcde+-*`,表达式变为`a - bcde+-* > f.x or 1+4<45 and 1+2=3`(第五层，解析乘法)  
8. 解析 `a - bcde+-*`,得到`abcde+-*-`,表达式变为 `abcde+-*- > f.x or 1+4<45 and 1+2=3`  
9. 从第五层返回第四层，解析比较表达式的右侧算数表达式，获得f.x,表达式变为`(abcde+-*-)f.x> or 1+4<45 and 1+2=3` （第四层，解析右侧算数表达式）  
10. 从第四层返回第三层，解析=右侧表达式，（实际上没有=）直接返回上一层  
11. 从第三层返回第二层，解析and右侧表达式(实际上没有and)，直接返回上一层  
12. 从第二层返回第一层，解析or右侧and表达式,下降到第二层，显而易见or右侧的and表达式是 `1+4<45 and 1+2=3`,变形后为 `(1 4 + 45 <)  (1 2 + 3= )and `(算数表达式和等号表达式解析省略)  
13. 从第二层返回 or 右侧表达式  `(1 4 + 45 <)  (1 2 + 3= )and `，与左侧表达式 `(abcde+-*-)f.x>` 结合，变为 `[(abcde+-*-)f.x> ] or [(1 4 + 45 <)  (1 2 + 3= )and ] `    


最后结果 [(abcde+-*-)f.x> ] or [(1 4 + 45 <)  (1 2 + 3= )and ]  
转换成中缀表达式加括号之后： (((a - (b * (c - (d + e)))) >
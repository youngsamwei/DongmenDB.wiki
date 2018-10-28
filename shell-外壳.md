与用户交换的 cmd 界面。

## 系统命令
在系统命令前需要加个.
### .open
作用：打开demodb数据库,如果demodb不存在，则新建。

命令格式： .open <数据库名>

举例： dongmendb>.open demodb

### .exit
作用：退出命令行。

### .parse <sql语句>
作用：解析sql语句，并打印。但不执行此sql语句。

### .opt <sql语句>
作用:解析并优化sql语句，并打印优化结果。但不执行此sql语句。

但dongmendb中并未实现优化，需要在[dongmensql/optimizer.c](https://github.com/youngsamwei/DongmenDB/blob/master/src/dongmensql/optimizer.c)中实现。

## 执行 sql 语句
执行sql语句时，可以直接输入，不需要在最前加点。

比如输入：
dongmendb>select * from student;

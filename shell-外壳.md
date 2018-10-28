与用户交换的 cmd 界面。

## 系统命令
在系统命令前需要加个.
### .open
命令格式： .open <数据库名>

举例： dongmendb>.open demodb

作用：打开demodb数据库,如果demodb不存在，则新建。

### .exit
退出命令行。

## 执行 sql 语句
执行sql语句时，可以直接输入，不需要在最前加点。

比如输入：
dongmendb>select * from student;

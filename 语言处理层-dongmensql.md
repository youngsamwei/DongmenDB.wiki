## create
create语句用到的数据结构在[sql_stmt_create_](https://github.com/youngsamwei/DongmenDB/blob/master/include/parser/statement.h)中定义，语句解析实现在[exp_01_01_create_table.c](https://github.com/youngsamwei/DongmenDB/blob/master/src_experiment/exp_01_stmt_parser/exp_01_01_create_table.c)。

dongmendb已经实现了基本的create。

## insert
insert语句用到的数据结构在[sql_stmt_insert_](https://github.com/youngsamwei/DongmenDB/blob/master/include/parser/statement.h)中定义，实现在[exp_01_02_insert.c](https://github.com/youngsamwei/DongmenDB/blob/master/src_experiment/exp_01_stmt_parser/exp_01_02_insert.c)。

dongmendb已经实现了基本的insert。

## select
select语句用到的数据结构在[SRA_t](https://github.com/youngsamwei/DongmenDB/blob/master/include/dongmensql/sra.h)中定义，实现在[exp_01_03_select.c](https://github.com/youngsamwei/DongmenDB/blob/master/src_experiment/exp_01_stmt_parser/exp_01_03_select.c)。

dongmendb已经实现了基本的select。

## delete
delete语句用到的数据结构在[sql_stmt_delete_](https://github.com/youngsamwei/DongmenDB/blob/master/include/parser/statement.h)中定义，实现在[exp_01_05_delete.c](https://github.com/youngsamwei/DongmenDB/blob/master/src_experiment/exp_01_stmt_parser/exp_01_05_delete.c)。

dongmendb未实现delete，作为实验任务。

## update
update语句用到的数据结构在[sql_stmt_update_](https://github.com/youngsamwei/DongmenDB/blob/master/include/parser/statement.h)中定义，实现在[exp_01_04_update.c](https://github.com/youngsamwei/DongmenDB/blob/master/src_experiment/exp_01_stmt_parser/exp_01_04_update.c)。

dongmendb未实现update，作为实验任务。

## column

## relational algebra

## 关系代数查询优化

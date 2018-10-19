实现数据库的管理：数据库打开，关闭等。

dongmendb 的数据库以文件夹为单位，文件夹名称作为数据库名称，每个表保存在独立的文件中，以扩展名 tbl 作为结尾。
系统表也保存在独立的文件中，也以扩展名 tbl 作为结尾。

### 数据存取层 recordfile

实现数据存取层的逻辑数据文件的管理：逻辑文件的打开，关闭，以记录为单位进行读写操作等；

### 数据存储层 filemanager

实现数据存储层的物理数据文件的管理：物理文件的打开，关闭，以块为单位的外存读写操作等。

### 完整性管理 integrity manager

实现数据库的完整性管理：约束的定义，检查与处理。

#### 约束的系统表结构

系统表 integrity(name,tablename,typename, expression),
name:约束名称；
tablename：表名称；
fieldnames:字段名称列表；
reftablename:外键中被引用的表名称；其他约束为空
reffieldnames：外键中被引用的字段名称；其他约束为空
typename：约束类型名称；（primary key， foreign key，check，null，default）
expression：约束定义；(check 时为布尔表达式，null 时为 null 或 notnull，default 为表达式，主外键时为空)

#### 约束的检查

在执行 insert，update，delete 时检查约束是否被满足。

#### 约束的处理

如果不满足约束，则拒绝执行该语句。

#### 约束的管理

在 create table 中定义约束；
使用 alter table 增加，删除，修改约束；

### 安全性管理 security manager

实现数据库的安全性管理：权限的定义，检查与处理。

#### 权限的系统表结构

系统表 security(rightname，tablename，username）
rightname：权限名称；
tablename：表名称；
username：用户名称；

用户表 user（username，password，status）
username：用户名；
password：密码；
status：状态；

#### 权限的检查

在执行 select，insert，update，delete 等语句之前检查该用户是否拥有目标表上的相应权限。

#### 权限的处理

如果不满足权限要求，则拒绝执行该语句。

#### 用户与权限的管理

使用 create user；drop user 管理用户；
使用 grant ，revoke 语句管理权限。

### 元数据管理 metadata manager

实现系统表的管理：表信息，字段信息等。

### 日志管理 log manager

实现日志管理：日志读写。

### 缓冲区管理 buffer manager

实现数据库的缓冲区管理：以块为单位管理缓冲区。

### 事务管理 transaction manager

### 索引管理 index manager

#### 索引的存储

索引表 index(tablename, fieldname, asc, order)
tablename:表名称；
fieldname：字段名称；
asc：是否升序；
order：若多字段索引，说明字段顺序；

索引数据文件以表名作为文件名，以 idx 作为扩展名。存储采用 B+树结构。
索引数据表 indexdata(value, block, seq)
value：索引字段值；
block：对应记录的存储块编号；
seq：块中顺序编号

#### 索引的维护

在 insert，update，delete 时，更新索引表中的数据；

#### 索引相关操作的实现

实现 table scan，index join 等物理操作；

#### 索引的定义

使用 create index，drop index 定义索引。

### 封锁管理 lock manager

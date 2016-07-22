# 简介

这个包封装了操作mysql最常用到的一些方法。

driver部分使用了[go-sql-driver](https://github.com/go-sql-driver/mysql)

# 用法

## Dao

这个对象用于直接操作mysql，里面有一些基础操作方法和常用方法的封装。

### 基础读写方法

#### 写操作基础方法

```
func (this *Dao) Exec(query string, args ...interface{}) (sql.Result, error)
```

#### 读操作基础方法

##### 读多个结果

```
func (this *Dao) Query(query string, args ...interface{}) (*sql.Rows, error)
```

##### 读一个结果

```
func (this *Dao) QueryRow(query string, args ...interface{}) *sql.Row
```

### 事务操作

```
func (this *Dao) Begin() error
func (this *Dao) Commit() error
func (this *Dao) Rollback() error
```

事务开启后的读写，都可以直接调用本包中封装的所有读写方法，无须额外判断。

### 常用读写方法

示例table如下：

```
mysql> desc test_mysql;
+-----------+------------------+------+-----+-------------------+----------------+
| Field     | Type             | Null | Key | Default           | Extra          |
+-----------+------------------+------+-----+-------------------+----------------+
| id        | int(11) unsigned | NO   | PRI | NULL              | auto_increment |
| add_time  | timestamp        | NO   |     | CURRENT_TIMESTAMP |                |
| edit_time | timestamp        | NO   |     | CURRENT_TIMESTAMP |                |
| name      | varchar(20)      | NO   | UNI |                   |                |
+-----------+------------------+------+-----+-------------------+----------------+
```

#### 插入

```
func (this *Dao) Insert(tableName string, colNames []string, colsValues ...[]interface{}) (sql.Result, error)
```

使用最常用的插入sql来解释：

```
intert into "tableName" (colNames ...) values (colsValues[0]), (colsValues[1]) ...
```

示例：
```
r, e := dao.Insert(
    "test_mysql",
    []string{"name"},
    []interface{}{"a"},
    []interface{}{"b"},
    []interface{}{"c"},
)
```
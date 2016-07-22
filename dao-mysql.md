# 简介

这个包封装了操作mysql最长用到的一些方法。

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

##### 

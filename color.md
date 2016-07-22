# 简介

这个包能为在终端中输出的信息添加颜色。

# 用法

## 内置颜色

内置支持：Black、Red、Green、Yellow、Blue、Maganta、Cyan、White，调用对应颜色名称的方法即可。

示例：
```
package main

import (
	"fmt"

	"andals/gobox/color"
)

func main() {
	rc := color.Red([]byte("Red"))

	fmt.Println(string(rc))
}
```
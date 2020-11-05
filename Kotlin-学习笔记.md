# 基础语法
## 函数
1. 基本函数语法
> 
    fun sum(x : int, y : int) : int {
        return x + y
    }
> 可以省略return, 最后一行作为返回值：

    fun sum(x : int, y : int) : int {
       x + y
    }


**注意：**

> * 函数参数类型不能省略，非Unit函数返回值类型不可省略


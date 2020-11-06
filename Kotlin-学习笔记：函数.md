# 基础语法
## 函数
1. 基本函数语法
> 
    fun sum(x: int, y: int) : int { // 返回值类型不能省略,否则认为返回值是Unit类型，编译会报错
        return x + y
    }
> 可以省略return, 最后一行作为返回值：

    fun sum(x: int, y: int) : int { // 返回值类型不能省略
       x + y
    }
> 可以省略 {},用 = 代替：

    fun sum(x: int, y: int) = x + y  // Kotlin会自动推导返回值类型，= 后面不要有{}，否则就成为Lambda表达式了
> 默认参数值：

    fun toInt(str: String, defaultVal: int = 0): int {
        // todo
        return val;
    }


**注意：**

> * 函数参数类型不能省略，非Unit函数返回值类型不可省略

2. 匿名函数
> 
    fun(x: Int, y: Int) : Int {
        x + y
    }

3. Lambda表达式：
> 
    { x: Int, y: Int -> x + y }
**注意：**
> * 一定要用{}括起来

4. 函数的类型
> 
    无参：() -> Unit
    有参：(Int, Int) -> Int  或者 (x: Int, y: Int) -> Int
    参数可空：(x: Int, y: Int?) -> Int
    函数做为形参：((Int)->Int) -> Int
    函数做为返回值：（Int）->((Int)->Int) 或者 (Int) -> Int -> Int
    函数类型可空：((Int)->Int)?

5. 高阶函数：以函数做为形参或返回值的函数, 是Kotlin函数式编程的基石
> 
    fun sum(x: int) = { y: int -> x + y }
> 使用：sum(1)(2)

5. 扩展函数：infix fun
> 
    infix fun Int.times(str: String) = str.repeat(this)
> 使用：println(2 times "Hello ")  // 输出 "Hello Hello "
> **注意：** 并没有真正的在类中增加一个成员函数，所以超出了该函数的作用范围就不能使用了

6. 操作符重载函数：operator fun
> 
    operator fun Int.times(str: String) = str.repeat(this)
> 使用：println(2 * "Hello ")  // 输出 "Hello Hello "
> 
> 参考：操作符与函数的对应关系：[bracket-access syntax](https://kotlinlang.org/docs/reference/operator-overloading.html?&_ga=2.94348181.904008356.1604629978-625979770.1604629978#indexed)

7. 变长参数：vararg
> 
    fun printAll(vararg messages: String) {
        for (str in messages) println(str)
    }
    printAll("A", "B", "C")
    
    fun printAllWithPrefix(vararg messages: String, prefix: String) {
        for (str in messages) println(prefix + str)
    }
    printAllWithPrefix("A", "B", "C", prefix = "m-") // 参数prefix需要显示指定

    fun log(varargs messages: String) {
        printAll(*messages)  // 透传变长参数
    }
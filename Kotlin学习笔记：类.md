# 类的声明
>
    class Study
    
    class StudySomething(val str: String)
    
    class StudyTimed(val str: String, var time: Long) {
        // class Body
    }

# 继承
> Kotlin 的类和函数默认是final的，不可以被继承/重写，要用open 关键字显示申明
    
    open class Dog {
        open fun say() {
            // todo
        }
    }
    
    class Yorkshire : Dog() {  // 基类后面有(), 如果基类构造函数是有参的，那也得带上参数
        override fun say() {  // 重写函数或属性需要用override关键字
            // todo
        }
    }

> 类构造器参数如果没有加 val 或 var, 就不是类成员变量

    class lion(name: String) {
        fun say() {
            println(name)   // 编译报错，访问不到name
        }
    }

    var lionA = lion("A")
    println(lionA.name)   // 编译报错，找不到lionA.name变量
使用Mimo应用学习Swifty语言，笔记如下：

****

##1. 变量Variable

* ###更改变量的值###
    
    通过Var定义变量一个值和变量类型，如果要更改该变量的值，那么直接不用Var即可，示例如下：

    ` Var task = "Learn how to code"`
   
    `task = "Scout for worms" `

    > 变量task的新值被赋值为Scout for worms

* ##声明变量var则声明了其变量格式##

    通过var声明了一个变量，那么也就声明了其格式，后续的赋值则必须遵循该格式，例如：

    `var current = 1`

    `current = 2`

    > 最开始声明current的时候已经定义为整数型，所以后续更改变量时必须是整数，如果current = 1.2则会报错

    > 还有一种声明变量类型的方法，直接赋值为Int, Float等，例如var current: Int
    
* 变量Variable和常量Constant

    对变量声明时用var，对常量声明时用let

    变量是声明后是可以重新赋值的，但是常量在声明后则无法赋值，例如：

    ` let myGoal = 10 `

    ` var current = 0 `

    > 如上代码，myGoal是常量，我们则无法更改他的值；但是current是变量，我们则可以更改

* 声明数组Tuple

    数组由多个值组合，声明一个数组跟声明一个变量方法类似，如下：

    ` let person = ("Yang fan", 25, "Male") `

    > 如上所示，定义了一个数组person，其中有三个元素

* 展示数组中的某个元素

    可以使用print(tupleName.0,1,2....)，tupleName是数组名称，0代表第一个元素，1代表第二个，以此类推；如下：

    ` let person = ("Yang fan", 25, "Male") `

    ` print(person.1) `

          25

    > 输入数组person中的第二个元素，则是25


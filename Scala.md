Scala

## 1、概述

- 衡量大数据工程师的水平 --> Spark <-- Scala

- > 不要盲目跟风新版本
  >
  > - 老项目如果满足客户需求,也很稳定,就不要跟风,给自己找事做(可能出现bug，或不兼容问题)
  >   - 一般老项目原先用什么版本写的，很少去改动
  > - 有新项目，才用最新版本，而且这个最新版的，尤其是底层的，最好让它先有一段时间，让别人去发现bug
  >   - 就比如jdk，就是最底层的，最好让它发布有个一年比较稳定，发行一个稳定版，我们才去用
  > - 优化的时候可以跟风！

- 快速掌握Scala
  - 学习Scala特有的语法
  - 搞清楚Scala和Java的区别
  - 学习规范和正确的使用Scala

### 快速开发入门

- HelloScala.scala

  ```scala
  // object HelloScala表示一个伴生对象
  object HelloScala {
    /*
    def ：函数的定义
    main ：函数名
    arg : Array[String] ：arg是形参名，在Scala中变量的名称写在前面，类型写在后面
    : Unit：返回值类型 Unit表示Java的void
    =后面是方法体
    */
    def main(arg : Array[String]): Unit = {
      println("hello,scala")
    }
  }
  ```

- 反编译后，生成两个.class

  - HelloScala.class

    ```java
    public final class HelloScala {
      public static void main(String[] paramArrayOfString){
        // 调用伴生对象的main()，所以程序真正的入口是伴生类的main()
        HelloScala$.MODULE$.main(paramArrayOfString);
      }
    }
    ```

  - HelloScala$.class

    ```java
    public final class HelloScala$ {
      // MODULE$的类型是HelloScala$，底层是一个静态属性
      // public static final HelloScala$ MODULE$;
      public static final MODULE$;
      // MODULE$在静态代码块中初始化
      static {
        // MODULE$ = new HelloScala$();
        new ();
      }
    
      public void main(String[] arg) {
        Predef$.MODULE$.println("hello,scala");
      }
        
      private HelloScala$() { 
          // ?
          MODULE$ = this; 
      }
    }
    ```

    - HelloScala$是伴生对象、HelloScala是HelloScala$对应的伴生类
      - 尽管我们没有写HelloScala$的伴生类，但是Scala会默认提供给我们一个对应的伴生类
    - Scala是一种纯面向对象语言，老马认为静态不属于面向对象，所以==Scala里移除了static关键字==，但是Java又支持static，Scala要做到兼容，所以老马把任何一个类分为伴生类和伴生对象
      - ==class 伴生类存放非静态内容，object 伴生对象存放静态内容==
      - 即放到object里的内容都是静态的，无需加static，也加不了

### Scala执行流程分析

![img](images/clip_image001.png)

- Scala可以使用scala一步完成编译运行，但是不推荐，因为速度慢

### Scala程序开发注意事项

- Scala源文件以 ".scala" 为扩展名
- Scala程序的执行入口是main()函数
  - 伴生对象的main()底层被它的伴生类的main()包装
- Scala语言严格区分大小写。
- Scala方法由一条条语句构成，每个语句后==不需要分号==（Scala语言会在每行后自动加分号）
  - 如果在同一行有多条语句，除了最后一条语句不需要分号，其它语句需要分号
  - 尽量一行就写一条语句
- 在scala中，==如果没有return，则以最后一句代码的结果作为返回值==

### Scala语言输出的三种方式

- 字符串通过+号连接（类似java）。

- ==printf==用法 （类似C语言）字符串通过 % 传值。（格式化输出）

- ==字符串通过$引用==（类似PHP）。

  ```scala
  object InputDemo {
    def main(args: Array[String]): Unit = {
      val age = 10
      val sal = 8999.9151
      val name = "小王吧"
      // printf用法
      // %.2f 进行四舍五入，保留两位小数
      printf("信息如下 age = %d , sal = %.2f name=%s \n", age,sal,name)
  
      // 当出现s""方式时，表示编译器对字符串中的$进行解析（有变量需要替代）, 也可以进行方法调用
      // 不需要担心这种方法效率低下，因为Scala是静态语言，在编译时已经把变量替换成值
      println(s"信息如下 age = $age , sal = $sal , name=$name")
      // 如果要对age进行运算，只要使用{}包起来就行了，如果不包，+1就当做字符串的一部分
      // 也可以使用${}在字符串中调用函数
      // 如果调用的是对象的属性或方法，记得必须使用{}括起来，否则只会认为$person是变量，而.name还是.say()都认为是普通的字符串内容
      println(s"信息如下 age = ${age + 1} , sal = $sal name = $name info = ${sayOk()}")
    }
    def sayOk(): String = {
      "你好 sayoK"
    }
  }
  ```

### Scala的注释类型

- 单行、多行、文档注释都和Java一样

- 文档注释命令：scaladoc -d xxx（生成文档的目录地址，不存在会自动创建）xxx.scala

- 文档注释可以添加@example表示示例

- > 养成注释的好习惯，至少要为一个类写一个注释

- _的作用总结：
  - _表示给var成员变量一个默认值
  - _表示把方法的地址赋值给变量
  - (_)表示形参只有一个，且该形参类型确定
  - _表示通配符*，用在import包

## 2、变量

- **变量**相当于内存中一个==数据存储**空间**==的表示，你可以把变量看做是一个房间的门牌号，通过门牌号我们可以找到房间，而通过变量名可以访问到变量（值）

### 2.1、变量声明

- 先声明（变量声明时==必须显示初始化==）、后使用

- 变量声明的基本语法
  - var | val 变量名 [: 变量类型] = 变量值
  - ==var修饰的变量可变，val修饰的变量不可变== ![1546612469229](images/1546612469229.png)
    - assignment[赋值]，Reassignment to val 重新赋值报错

    - 注意：是变量值不可变，对于AnyRef类型，即对象的引用或地址不可变，但对象的var属性可变
      - 比如: 自定义对象、数组、集合等等
  - 为什么Scala要人为地把变量分为可变和不可变呢？
    - 老马在这里做了点有意思的==优化==，Java的变量没有分为可变不可变，以集合为例，Java底层为了保证集合的线程安全，都会加入线程同步的代码，这样效率就比较低，即使你这个变量在整个操作过程中从来都没有变过，只是读取，也要加入线程同步的代码导致效率比较低，而Scala在编译时就把变量分为可变和不可变，这样就可以让我们根据实际的开发需求，来规定我们的变量是可变的还是不可变，提高效率
    - ==推荐尽量使用val==，在Scala中默认全部使用val，因为它认为val不变就没有线程安全的问题，效率就高

- 注意事项

  - 声明变量时，类型可以省略，使用类型推断

    - 在Idea查看数据类型

      ![1546613709906](images/1546613709906.png)

  - 不同于动态语言php或js，Scala==变量类型确定后，就不允许修改==，说明Scala是强数据类型语言

    - ![1546612609636](images/1546612609636.png)

  - val修饰的变量在编译后，等同于加上final

    ```scala
    object VarDemo {
      var var1 = 10
      val var2 = 20
    }
    // 反编译后
    public final class VarDemo$
    {
      ...
      // var val1
      private int var1;
      // val var2
      private final int var2;
      ...
    }
    ```

  - ==_表示给var成员变量一个默认值==

    - 要使用必须指定类型，否则类型不明确
    - 局部变量和val成员变量必须显示初始化

    ![1546761893542](images/1546761893542.png)

### 2.2、数据类型

- Scala与Java有着相同的数据类型，在Scala中**所有数据类型都是对象**，也就是说Scala并不区分基本类型和引用类型，这些类型都是对象，只要你使用基本数类型，在底层都会转成对应的包装类

  - ```scala
    object ConvertionDemo {
      val num : Int = 1
      def main(args: Array[String]): Unit = {
        println(num)
      }
    }
    
    public final class ConvertionDemo$ {
      private final int num;
      public void main(String[] args) {
        // 使用基本数类型，在底层都会转成对应的包装类
        // BoxesRunTime.boxToInteger(num()) int --> Integer
        Predef..MODULE$.println(BoxesRunTime.boxToInteger(num()));
      }
    }
    ```

  - 对于Scala来说一切皆对象，所以所有数据类型都是对象，所以==字符串常量、常量/字面量也是对象==![](images/1546614439174.png)

- 层级关系[Class Hierarchy]

  - 子类和父类的继承关系[Subtype]
  - 隐式转换[implicit Conversion]

  ![img](images/clip_image002.png)
  - 在Scala中数据类型分为两大类型：==AnyVal值类型、AnyRef引用类型==

  - 在Scala中AnyVal和AnyRef的父类是Any, 即==Any是Scala中所有类的根类型==，类似Object【接收】

  - AnyVal是值类型，类似Java的基本数据类型，但是这里是以对象方式来体现

  - AnyRef是引用类型，包括了Scala的集合，Scala其它类（自定义类），还有就是Java类

  - 在图中可以看到，Scala的AnyVal的转成仍然可以是从低精度 -> 高精度自动转换，这个规则和Java一样

  - StringOpc是对String的包装，就是String

#### 2.2.1、整数类型

| 数据类型 |                             描述                             |
| -------- | :----------------------------------------------------------: |
| Byte [1] |                -128 [-(2^7)] ~ 127 [(2^7-1)]                 |
| Short[2] |                        -32768 ~ 32767                        |
| Int  [4] |                   -2147483648 ~ 2147483647                   |
| Long [8] | -9223372036854775808 [-(2^(64-1))] ~ 9223372036854775807 [2^(64-1)-1] |

- 为什么Byte类型的数值区间是-128到127？【面试题】

  - Byte是一个字节，一个字节有8位，且最高位是符号位
  - 正数0111 1111，所以正数最大是127
  - 假设负数最大为1111 1111（原码），1000 0000（反码），1000 0001（补码），这个是-127，再-1就是1000 0000，所以负数最大是-128
  - 原本二进制的-0、+0都是0，于是就把-0当做负数最大，所以Byte的负的最大是-128

- Scala的==整型**常量**默认为Int型==，要声明Long型常量须后加l或L

  - 整型常量默认为Int类型的理解：注意是常量！给一个数，比如10，默认就认为10是Int类型

  ```scala
      // 整型默认是int，类型推断直接就是Int
      val num1 = 10
      // 要声明为Long类型，要么在字面量后加l或L，要么直接指定类型
      val num2 = 1L
      val num3 : Long = 1
      
      // 因为整型 常量默认是Int类型，但是这个值直接超过了Int范围，所以编译器直接报错
      // val num4 = 9223372036854775807
      
      // 查看Int的取值范围，其他类型可以类比
      println("max = " + Int.MaxValue)
      println("min = " + Int.MinValue)
  ```

  >使用数据类型时，原则上是尽量使用小的数据类型，保小不保大，比如age最多就使用Short
  >
  >如果使用Long，Short和Long相差6个字节，如果有20亿条数据，则会浪费11G的空间

#### 2.2.2、浮点类型

|            数据类型            |                       描述                       |
| :----------------------------: | :----------------------------------------------: |
|  Float [4]：精确到小数点后8位  |           -3.4028235E38 ~ 3.4028235E38           |
| Double [8]：精确到小数点后16位 | -1.7976931348623157E308 ~ 1.7976931348623157E308 |

- Scala的==浮点型**常量**默认为Double类型==，要想声明Float型常量，须后加f或F

  - 还是再强调一次，浮点型常量 默认是Double类型，给一个数1.1，默认认为1.1是Double类型
  - 所以var f:Float = 1.1 是错的

- 浮点型常量有两种表示形式

  - 十进制数形式：5.12、512.0f、.512（必须有小数点）
  - 科学计数法形式：5.12e2（5.12*(10^2)）、5.12E-2（5.12/(10^2)） 

- 为什么Int和Float都是4个字节、Float的范围要远远大于Int？

  - Int是准确值
  - 浮点数都是近似值
    - Float在内存中占4个字节，共32位，但是浮点数在内存中是这样的：
    - V = (-1) ^ s * M * 2 ^ E
    - ![xiaoshu](images/xiaoshu.png)
    - Float的32位不是简单的直接表示大小，而是按照一定的标准分配的。其中第1位，==符号位==，即S。接下来的8位，==指数域==，即E。剩下的23位，==小数域==，即M，M的取值范围为[1，2）或[0，1）。也就是说，Float在内存中的二进制值不是直接转换为十进制数值的，而是按照上述公式计算而来，通过这个公式，虽然只用到了4个字节，但是Float却比Int的最大值要大。
  - 归根结底，Int存放的是数值，而Float存放的则是一种逻辑规则。

- ==浮点数本身就是近似值，所以运算后的结果也必然是近似值==，所以如果要比较浮点数，不要让一个浮点数和另外一个经过运算的浮点数做比较，可能会有精度的损失

  ```scala
      val num1 = 8.1 / 3
      val num2 = 2.7
      val num3 = 2.7
      println(num1 == num2) // false
      // 在除的时候知道是个小数，但它在存放的时候不知道什么时候才能除完，所以它就一直除除除除除到精度最大的位置才结束
      println(num1) // 2.6999999999999997
      // 没有运算，这两个浮点数的存储方式完全一样就为true
      println(num2 == num3) // true
  ```

> 尽量使用Double类型。如果使用Float类型，精度损失（Float只精确到小数点后7位，小数超过7位就会出现精度损失）可能会造成运算结果都是错的，还找不到原因，因为代码逻辑上还没有问题
>
> 所以建议：如果对精度要求高，使用Double；
> 如果不知道精度要求，也使用Double；
> 除非明确知道对精度要求就是不高，就在小数点后7位以内才使用Float

```scala
    println(0.1234567890123456f) // 0.12345679
    println(0.1234567890123456)  // 0.1234567890123456
```

#### 2.2.3、字符类型

- 字符常量是用单引号''括起来的单个字符，占用2个字节，使用Unicode字符集

- Scala也允许使用转义字符'\'来将其后的字符转变为特殊字符型常量。例如：var c3 = '\n'

- 可以直接给Char赋一个整数，然后输出时，会按照对应的Unicode字符输出

  - Unicode字符集包括了ascii码

- Char类型是可以进行运算的，相当于一个整数，因为它都对应有Unicode码

  ```scala
      // 必须指定类型为Char，因为97常量默认为Int类型
      val c1 : Char = 97
      // 这里输出的是97码值对应的字符
      println("char=" + c1) // 'a'
      // 可以作为一个整数进行运算
      var num = 10 + c1 + 'b'
      println(num) // 10 + 97 + 98 = 205
  
      // var c2 : Char =  'a' + 1 错误 计算结果为Int -> Char
  
      // 如下修改，就可以
      var c2 : Char =  ('a' + 1).toChar
      var c3 : Long =  'a' + 1
  ```

#### 2.2.4、布尔类型

- Boolean类型只允许取值true和false
- Boolean类型占1个字节
- Boolean类型适于逻辑计算，一般用于程序流程控制

#### 2.2.5、Unit、Null、Nothing

| 数据类型 |                             描述                             |
| :------: | :----------------------------------------------------------: |
|   Unit   | Unit类型表示无值，和其他语言中void等同。用作不返回任何结果的方法的结果类型。<br />Unit只有一个实例值：()，这个实例也没有实质的意义 |
|   Null   | ==Null是所有AnyRef的子类==<br />Null类型只有一个实例值null<br />==null==可以赋值给任意AnyRef类型，但是==不能赋值给AnyVal类型==，因为Null是AnyRef的子类 |
| Nothing  | ==Nothing类型是所有类型的子类==<br />当一个函数，我们确定没有正常的返回值，可以用Nothing来指定返回类型，这样有一个好处，就是我们可以把返回值（异常）赋给其它的函数或者变量（兼容性） |

- Unit

  ```scala
    def main(args: Array[String]): Unit = {
      val res = say()
      println("res = " + res) // res = ()
      
      // 代码块{}可以当做一个表达式来使用
      // {}内什么都没写，res1就是Unit类型，即空的块表达式{}的值是()
      // 如果res = {"abc"}，res类型是Stirng
      val res1 = {}
      println("res1 = " + res1)	// res1 = ()
    }
  
    def say(): Unit ={
      println("hello")
    }
  ```

- 在Scala中有两个特殊类型Null，和Nothing，称为底层类（bottom class）

- Nothing是所有类型的子类，它的价值在于==可以把Nothing类型的值返回给任意的数据类型或者返回给任意的函数==，Nothing可以==作为没有正常返回值的方法的返回类型==，非常直观的告诉你这个方法不会正常返回，而且由于Nothing是其他任意类型的子类，他还能==跟要求返回值的方法兼容==

  - 如果Nothing作为方法的返回值类型，表示该方法没有正常返回值（抛异常）

  ```scala
  // 以后看到方法返回值类型为Nothing就知道这个方法没有正常返回值，是专门用来抛异常或检测错误用的
  // 因为Nothing是任何类型的子类，所以可以不停地往上抛，任何一个变量都可以接收
  def f1() : Nothing = {
      // throw表达式的类型就是Nothing
  	throw new Exception()
  }
  def test() : Int = {
      throw new RuntimeException
  }
  ```

  - Nothing类型没有实例，它对于==泛型结构==是有用处的。举例：空列表Nil的类型是List[Nothing]，它是List[T]的子类型，T可以是任何类。（父类引用指向子类对象）

    ```scala
        println(Nil.isInstanceOf[List[Nothing]]) // true
        val res = Nil
        println("res=" + res) // List()
    
        val cols: List[String] = Nil //
        val cols2: List[Int] = Nil //
    
        println(cols + " " + cols2) // List() List()
    ```

### 2.3、值类型换

#### 2.3.1、基本隐式转换

- 隐式转换implicit conversion，把Java那套拿过来用

- 当Scala程序在进行赋值或者运算时，精度小的类型自动转换为精度大的数据类型，这个就是自动类型转换

- 数据类型按精度（容量）大小排序为

  - Byte --> Short --> Int --> Long --> Float --> Double
  - Char --> Int

- ==Byte、Short和Char之间不会相互自动转换==

- 有多种类型的数据混合**运算**时，系统首先==自动将所有操作数**转换**成容量最大的数据类型==，然后再进行计算

  - Byte、Short、Char他们三者可以计算，在计算时首先转换为Int类型

- 自动提升原则： 表达式==**结果的类型**自动提升为操作数中**最大的类型**==

- 当我们把精度（容量）大的数据类型赋值给精度（容量）小的数据类型时，就会发生精度（容量）溢出，造成精度损失，就会报错，反之就会进行自动类型转换

- **编译器赋值顺序**

  - 如果没有类型转换（==没有运算==），==只看范围大小==（是否越界，能不能装的进去）

  - 如果有类型转换（==有运算==就有类型转换，有转换就会开辟空间），就会加入==类型判断==（容量是否溢出）

    ```scala
        // Byte是一个字节，10能装进Byte么（10有没有超过Byte的范围），能就直接装进去
        val b : Byte = 10
        val c : Char = 90
    
        // 发生运算，会将所有数据转换为容量最大的数据类型。
        // Byte、Short、Char计算时会转换成Int类型（有类型转换），结果也是Int类型
    
        // 报错原因：从编译器给数据分配的空间大小来解释
        // val s : Short = b + c是先运算后赋值，即先执行b + c再赋值给s
        // 所以b、c首先自动转换为Int类型（开辟空间），然后把计算的结果存起来（开辟空间）
        // 就会把结果存入4个字节的Int类型中，最后再执行赋值给s的操作
    	// 发现4个字节的容量放进2个字节的容量，会造成容量溢出，所以报错！
    
        // 而上述 val b : Byte = 10，并不会把10事先放入一个Int类型中，再放入Byte，而是仅仅判断10有没有超过Byte的范围，没有超过，就直接把10放进去
        // val s : Short = b + c
        // val s2 ：Short = 10 + 90
        val s3 : Short = 100
    	
        // 正确的，因为可以【类型推断】
        val s4 = b + c
        
        val l = 1L
        val s5 = l + b // s5类型推断是Long类型
    	
        val i = 1
        // val b1 : Byte = i  Int -> Byte 
    ```

- 高级隐式转换和隐式函数：放在高级部分专门用一个章节来讲解

#### 2.3.2、强制类型转换

- 自动类型转换的逆过程：将容量大的数据类型转换为容量小的数据类型。

- 使用强制转换函数toXxx完成强制类型转换，但可能造成精度降低或溢出（==截断==），格外要注意。

- 强制转换函数只针对于==最近的操作数有效==，往往会使用小括号提升优先级

  ```scala
      // 10 * 3 + 6 * 1 = 36
      var num : Int = 10 * 3.5.toInt + 6 * 1.5.toInt
      // 35 + 9 = 44
      var num2 : Int = (10 * 3.5 + 6 * 1.5).toInt
      // 强制类型转换，截断
      println(8.99.toInt) // 8
  ```

- Char类型可以保存Int的常量值，但不能保存Int的变量值，需要强转
  - Int常量值，只是一个值，判断范围看能不能装进Char中
  - 变量是内存中一个数据存储空间，注意是空间，Int类型的变量，是一个空间，直接放入比它小的空间，报错

#### 2.3.3、基本数据类型和String类型的转换

- 基本数据类型 --> String：1 + ""即可

- String --> 基本数据类型："xxx".toXxx

  - 要确保String类型能够转成有效的数据，比如"hello"不能转成整数，会抛出一个NumberFormatException

    >在开发中，我们可以使用异常来处理业务逻辑

    - 不能转成对应类型就会抛出异常，可以利用这个机制做业务处理：通过是否捕获异常来判断是否转换成功

  - 如果字符串中有小数点，只能转成浮点类型，不能转成整型，因为在Scala中==不会进行字符串的截取，所以不能把"12.5"转换成Int类型==（PHP是可以的，把小数部分直接截掉），会直接抛NumberFormatException

    >我们写大数据程序的时候，对数据处理和类型转换用的特别的多，这一块没搞清楚后面会出现什么情况呢，你不敢下手，你老觉得到底是不是这样子你不敢肯定，所以为什么有的同学学到后面会学的很吃力呢？其实很简单，就是基础没有搞懂，你基础搞明白了，每一步都搞的很清楚，是不会有太大的问题的
    >
    >在处理数据的时候，很多数据都是从文件读取的，刚刚读进来的时候是字符串，你能不能转，有没有精度损失你要搞清楚，因为你们是大数据处理 --> 数据和类型（计算）

### 2.4、标识符的命名规范

- Scala中的标识符声明，基本和Java是一致的，但是细节上会有所变化

  - 允许的字符有：所有字母、下划线_、美元符$、数字

  - 数字不可以开头，意味着字母、下划线、美元符可以开头

  - ==首字符为操作符（比如+ - * /），后续至少再跟一个操作符==，而且只能跟操作符

    ![1546788016725](images/1546788016725.png)

    ![1546788270452](images/1546788270452.png)

    ```scala
        val +- = "hello"
        println("+- = " + +-) // +- = hello
    
        val ++ = 10 // 反证Scala中没有++、--操作
        println(+- + 10) // 20
    
        val +-*/=% = "+-*/=%这个变量名在底层编译为$plus$minus$times$div$eq$percent"
    
        val += = 10
        var num = 10
        num +=10
        println(num) // 20
        // num +=+=  Cannot resolve symbol +=+=
        num += 10
        println(num) // 30
        num += +=
        println(num) // 40
    ```

  - ==用反引号``可以包含任意字符串，即使是关键字也可以==

    - 跟MySQL一样，使用``可以包含关键字
    - MySQL中导出sql时，默认都会给表名加着重号，防止表名是关键字

    ```scala
    val `true` = 900
    // 使用时也要加``
    println("`true` = " + `true`)
    ```

- 举例说明

  ```scala
  h-b   // error
  x h   // error
  h_4   // ok
  _ab   // ok
  Int   // ok，【在Scala中Int是预定义标识符（不是关键字），我们要求大家不要这样使用】
  Float // ok 
  _     // error，编译不错，运行错误，原因是_有特殊的含义，表示忽略占位（_在Scala中有很多作用），不能当做变量名
  +*-   // ok
  +a    // error
  
      val Int = 10
      println("Int = " + Int) // 10
      
      val Float = "hello"
      println("Float = " + Float) // hello
      
      val String = 10
      println("String = " + String) // 10
  ```

- 变量名、函数名还是采用驼峰法

### 2.5、Scala关键字

- Scala有39个关键字：
  - package, import, class, object, trait, extends, with, type, forSome
  - private, protected, abstract, sealed, final, implicit, lazy, override
  - try, catch, finally, throw 
  - if, else, match, case, do, while, for, return, yield
  - def, val, var 
  - this, super
  - new
  - true, false, null
- Scala没有public关键字

## 3、运算符

### 3.1、算数运算符

```scala
var r1 : Int = 10 / 3   	// 10 / 3 结果还是Int类型
var r2 : Double = 10 / 3 	// 3 => 隐式转换 => 3.0
var r3 : Double = 10.0 / 3  // 3.3333333333333335
println("r3=" + r3.formatted("%.2f") )  // 3.33
println(9.87.formatted("%.1f")) // 9.9
```

- 对于除号/，它的整数除和小数除是有区别的：
  - 整数之间做除法时，只保留整数部分而舍弃小数部分。例如：var x : Int = 10/3，结果是3
- 当对一个数取模时，可以等价（取模的本质运算）==a % b = a - a / b * b==
  - -10 % -3 = -10 - (-10 / -3) * -3 = -10 - 3 * -3 = -10 + 9 = -1
  - 只看被除数，被除数为负数，结果为负
- ==Scala中没有++、--操作符==，需要通过+=、-=来实现同样的效果
- 如果需要对浮点数格式化（保留几位小数），可以使用formatted()
  - "%.nf"表示保留n位小数，且会进行四舍五入
  - formatted()返回值类型是String

```scala
 // 定义一个变量保存华氏温度，华氏温度转换摄氏温度的公式为：5/9*(华氏温度-100)，请求出华氏温度对应的摄氏温度，结果保留到小数点两位。[测试：232.5]
    val huashi = 232.5
    // 如果直接套用公式，不动脑子照搬照抄，很容易出错，要考虑语言的特性！
    // 5 / 9 永远都是0！
    val sheshi = 5.0 / 9 * (huashi - 100)
    println("huashi=" + huashi + " sheshi=" + sheshi.formatted("%.2f"))
```

### 3.2、关系（比较）运算符

- 关系运算符也叫比较运算符，==、!=、<、>、<=、>=
- 关系运算符的结果都是Boolean型，也就是要么是true，要么是false

### 3.3、逻辑运算符

- 与&&、或||、非!，连接多个条件（一般来讲就是关系表达式），最终的结果也是一个Boolean值
- &&同样遵守短路与、||同样遵守短路或

### 3.4、赋值运算符

- 赋值运算符就是将某个运算后的值，赋给指定的变量

- 赋值运算符的左边只能是变量，右边可以是变量、表达式、常量值/字面量

- =、+=、-=、*=、/=、%=、<<=(c <<= 2 ==> c = c << 2)、>>=、&=、^=、|=

- 运算顺序是==从右到左==

- 有两个变量，a和b，要求将其进行交换，但是不允许使用中间变量【面试题】

  ```scala
  a = a + b
  b = a - b // a + b - b
  a = a - b // a + b - a
  
  a = a ^ b
  b = a ^ b // a ^ b ^ b = a
  a = a ^ b // a ^ b ^ a = b
  ```

### 3.5、位运算符

|  &   |   按位与   | 全部为1才为1，否则为0 |
| :--: | :--------: | :-------------------: |
|  \|  |   按位或   |     一个为1就为1      |
|  ^   |  按位异或  |   相同为0，不同为1    |
|  ~   |  按位取反  |    0 -> 1，1 -> 0     |
|  <<  |    左移    |                       |
|  >>  |    右移    |                       |
| >>>  | 无符号右移 |                       |

- 二进制的最高位是符号位：0表示正数，1表示负数
- 正数的原码，反码，补码都一样
- 负数的反码 = 它的原码符号位不变，其它位取反
- ==负数的补码 = 它的反码 + 1==
- 0的反码，补码都是0 
- Scala源于Java，所以Scala没有无符号数，换言之，Scala中的数都是有符号的
- 在计算机运算的时候，都是以补码的方式来运算的
  - 为什么使用补码来运算呢？
    - 使用补码，负数和正数就统一起来，在计算机底层，其实没有乘法和除法，全部都是加法，2*3其实是2+2+2，但是运算速度特别快
  - 注意：运算的时候是补码，==运算的结果也是补码==，如果是负数需要转成原码来查看（补码推反码要-1）！
- ==符号位只在原码转反码时不变外，其它位操作都要参与==

```scala
-1 | -2
-1 1000 0001（原码） 1111 1110（反码） 1111 1111（补码）
-2 1000 0010（原码） 1111 1101（反码） 1111 1110（补码）
-1 | -2 ==> 1111 1111 （补码） 1111 1110（反码） 1000 0001（原码） ==> -1

-3 ^ -1
-3 1000 0011（原码） 1111 1100（反码） 1111 1101（补码）
-1 1000 0001（原码） 1111 1110（反码） 1111 1111（补码）
// 符号位也要参与位运算
-3 ^ -1 ==> 0000 0010 ==> 2 
```

### 3.6、运算符的特别说明

- Scala==移除了三目运算符==，使用if-else实现：if (条件表达式) 表达式 else 表达式

  - 移除三目运算符视乎成为一种流行，Go语言（区块链的主力语言）也去掉了三目运算符
  - Scala的设计理念：一种事情尽量只有一种方法完成，这样可以让代码风格更加统一，既然if-else可以完成就没必要保留三目运算符了
  - 在Java中if else不会返回值，注意Scala中的==if-else是表达式==，表达式是有返回值的！

  ```scala
  var a = 1
  var b = 2
  var c = -8
  var t = if (a > b) a else b
  var res = if (t > c) t else c
  println(res)
  
  // if-else不要求结果的类型一致！max是Any类型
  val max = if (3 > 5) "3" else 5
  ```

### 3.7、运算符的优先级

>不需要背，脑海里有个大体认识就可以了

| 类别 |               运算符               |   关联性   |
| :--: | :--------------------------------: | :--------: |
|  1   |        () [] 提升运行优先级        |   左到右   |
|  2   |                ! ~                 | ==右到左== |
|  3   |               * / %                |   左到右   |
|  4   |                + -                 |   左到右   |
|  5   |             >> >>> <<              |   左到右   |
|  6   |             > >= < <=              |   左到右   |
|  7   |               == !=                |   左到右   |
|  8   |                 &                  |   左到右   |
|  9   |                 ^                  |   左到右   |
|  10  |                 \|                 |   左到右   |
|  11  |                 &&                 |   左到右   |
|  12  |                \|\|                |   左到右   |
|  13  | = += -= *= /= %= >>= <<= &= ^= \|= | ==右到左== |
|  14  |                 ,                  |   左到右   |

- ==赋值操作基本上是最后执行==

### 3.8、键盘输入语句

- 在Scala中通过StdIn的object来获取，在object定义的方法和变量都是static性质，可以直接调用，所以我们可以直接使用StdIn的方法

  ```scala
      println("name")
      val name = StdIn.readLine()
      println("age")
      val age = StdIn.readShort()
      println("薪水")
      val sal = StdIn.readFloat()
      println("信息如下")
      printf("name=%s age=%d sal=%.2f", name, age, sal)
  ```

## 4、程序流程控制

- Scala语言中控制结构和Java语言中的控制结构基本相同，在不考虑特殊应用场景的情况下，代码书写方式以及理解方式都没有太大的区别

### 4.1、顺序控制

- 程序从上到下逐行地执行，中间没有任何判断和跳转
- Scala中定义变量时采用合法的==前向引用==

### 4.2、分支控制

- ==if else**表达式**==

- 单分支 if(条件表达式) {} 条件表达式必须是一个Boolean

- 双分支 if(条件表达式) {} else {}

- 多分支 if(条件表达式) {} else if(条件表达式) {} else if ... else {}

  - ==顺序往下依次判断，满足就进入，执行完就跳出分支==（只有一个执行入口）

  - 一般判断条件都是==从大到小==（如果是年龄，建议最好是从大到小），且各个判断条件都是互斥的

    ```scala
    if(score == 100) xxx
    else if(score > 80) xxx // 没必要再写score > 80 && score <= 99 多判断一次影响效率
    ```

>当我们一个值或者一个计算后的值，用了3次或者3次以上，我们应该用一个变量来保存，这是一个原则。当数据量特别大的时候，尤其是计算的值，如果不用变量保存，别人只计算1次，你要计算5次，你的速度就比别人慢很多！

- 注意事项：

  - 如果大括号{}内的逻辑代码只有一行，大括号可以省略

  - Scala中**任意表达式都是有返回值**的，也就意味着if else表达式其实是有返回结果的，具体返回结果的值取决于满足条件的代码体的最后一行内容

    ```scala
        //1. if else 可以直接作为表达式返回值
        //2. 返回的结果是什么类型，取决于具体逻辑
        val res = if (5 > 3) {
          //println("hello") 	 // res 是Any类型，res = ()
          "hello" 				// res 是String类型，res = "hello"
        } else {
          "world"
        }
        println("res=" + res) 
    ```

    - Scala在编译期间无法知道程序的逻辑是满足或不满足，所以无法推断出res变量的具体类型，所以就设定为Any类型（所有类型的公共超类型）

      ```scala
      val num = 60
      val res = if (num > 20) {
          "结果大于20"
      }
      // 注意：res还是Any类型，不是String类型，因为编译器不知道程序会不会进if
      ```

    - 如果if-else的两条分支结果都是确定的并且是相同的数据类型，那么res变量的类型就直接确定了

- 嵌套分支 if (条件表达式) { if(条件表达式) {} ... } else ...
  - 不要超过3层，阅读困难，也不是良好的编程风格，一般业务逻辑3层就可以控制，超过3层就使用其他方式来解决，在Java中就用switch case来处理，Scala就使用match case，总是有办法的。
  - 有一种情况是允许超过3层的，如果你写的是编译器才允许超过3层

- 在Scala中没有switch，而是使用模式匹配来处理

  - 很多语言都有switch，为什么Scala移除了switch呢？因为老马觉得其他语言的switch太low了，他其实是希望把switch的功能增强，所以把switch改成模式匹配，这个模式匹配比传统的switch强大很多，因为涉及到的知识点较为综合，所以放在以后专门的章节来讲解

### 4.3、循环控制

#### 4.3.1、for循环控制

- Scala也为for循环这一常见的控制结构提供了非常多的特性，这些for循环的特性被称为for推导式（for comprehension）或==for**表达式**==（for expression）
  - for循环表达式返回的往往是一个集合，为什么呢？你循环嘛，返回多个值嘛，多个值肯定放在集合里面
- 【MyIdea】**for循环的()内表示每次要执行循环体时，先要执行的初始化工作**

##### 4.3.1.1、范围数据循环方式

```scala
val start = 1
var end = 10
// for (i <- start to/until end（Range）或 具体的集合)
for (i <- start to end) { 
    // i 是变量，会存放从集合中遍历的元素
    // <-是推导符号，固定写法
    // for循环的<-后可以是start to end、start until end、或直接是集合
    	// start to end 表示从start到end，前后闭合
    	// start until end 表示从start到end-1，前闭后开
    	// 具体的集合可以是List、Array、Vector等，类似Java的增强for循环（其实就是从Scala带过来的）
    println("hello world" + i)
}
end = 11
for (i <- start until end) {
   println("hello world" + i) 
}
val arr = Array("苹果", "葡萄", "榴莲")
for (item <- arr) {
    println("item = " + item)
}

// 如果需要输出end到start，只要把Range或集合反转即可
for (i <- 0 to 10 reverse) {
    println("i = " + i)
}
// 注意：数组，也可以是一个字符串，因为字符串的本质就是字符数组
for (i <- "Hello") {
    println(i)
}
```

##### 4.3.1.2、循环守卫

- 循环守卫，即循环保护式，也称条件判断式、守卫。

- 保护式为true则进入循环体内部，为false则跳过本次循环，达到continue的效果（替换continue）

  - 注意：Scala中没有continue，因为老马认为continue不属于面向对象
  - 【MyIdea】有点细微区别是：以往我们使用Java的continue，习惯上往往是满足某个条件就跳过本次循环，而在Scala中我们是满足保护式才执行本次循环，不满足就跳过

  ```scala
  for (i <- 1 to 3 if i != 2) { 
      // 从[1,3]中取值给i，判断i是否满足保护式 i != 2，满足则执行循环体，不满足则跳过
      // 【MyIdea】好处：让我们更专注于{}的循环体的业务逻辑
      print(i + " ")
  }
  // 等价于
  for (i <- 1 to 3) {
      if (i != 2) {
          print(i + " ")
      }
  }
  ```

- 灵活使用循环守卫

  ```scala
  // 100以内的数求和，求出当和 第一次大于20的当前数是多少？
      var sum = 0
      var flag = false
      for (i <- 1 to 100; if !flag) {
        sum += i
        if (sum > 20) {
          println("i = " + i)
          flag = true
        }
      }
  ```

##### 4.3.1.3、引入变量

```scala
for (i <- 1 to 3; j = 4 - i) { // 没有关键字，所以范围后一定要加;来隔断逻辑
    // 每次从1到3的范围内取出来的值给i后，都会执行4-i把结果给j
    println("i = " + i + "j = " + j)
}
// 等价于
for (i <- 1 to 3) {
  val j = 4 - i // 【特别注意：是每次都重新创建一个变量j，所以不要想着在循环外部创建一个变量来当引入变量】
  println("i = " + i + "j = " + j)
}
// 等价于 java
for (int i = 1, j = 4- i; i <= 3; i++, j--) {
    System.out.println("i = " + i + "j = " + j)
}
```

##### 4.3.1.4、嵌套循环

```scala
for (i <- 1 to 3; j <- 1 to 3) { // 没有关键字，所以范围后一定要加;来隔断逻辑
    // 可以多层嵌套 for (i <- 1 to 3; j <- 1 to 3; k <- 1 to 3)
    println(s"i = $i j = $j")
}
// 等价于
for (i <- 1 to 3) {
    // 上述的【局限性】是不能在内层循环外写其他代码，比如：
    // println("hello")
    for (j <- 1 to 3) {
        println(s"i = $i j = $j")
    }
}
```

##### 4.3.1.5、循环返回值

- 注意开头说的，for循环也是表达式，是有返回值的
- 将遍历过程中处理的结果返回到一个新Vector集合中，使用yield关键字
  - 作用：对==集合的元素进行**统一处理**==返回一个新的集合
  - yield后不仅可以跟简单的处理，如果处理逻辑较为复杂，还可以使用==函数==处理
  - 返回的集合是什么样的，取决于yield后怎么写

```scala
  def main(args: Array[String]): Unit = {
    val res = for (i <- 1 to 10) yield i * 2
    println("res = " + res) // res = Vector(2, 4, 6, 8, 10, 12, 14, 16, 18, 20)

    // 如果处理逻辑较为复杂，yield后还可以使用函数
    val res2 = for (i <- 1 to 10) yield f1(i)
    println("res2 = " + res2)
  }

  def f1(n : Int): Int = {
    n * 2
  }
```

##### 4.3.1.6、使用{}代替()

- {}和()对于for表达式来说都可以

- for推导式有一个不成文的约定：当for推导式仅包含==单一表达式时使用()==，当其包含==多个表达式时使用{}==

- 当使用{}来换行写表达式时，就不用写;了

  ```scala
  for {i <- 1 to 3
  	j = 4 - i} { // 当使用{}来换行写表达式时，就不用写;了
  	println(s"i = $i j = $j")        
  }
  ```

##### 4.3.1.7、控制步长

- for循环默认是i++，且i默认是val类型，所以要实现控制步长，可以使用以下两种方式

  - 使用Range(start, end, step)控制步长

    - 如果需要倒叙遍历，可以Range(end, start, step)

    ```scala
    // Range底层使用的是until 【源码】
    /** Make a range from `start` until `end` (exclusive) with given step value.
     * @note step != 0
     */
    def apply(start: Int, end: Int, step: Int): Range = new Range(start, end, step)
    ```

    ```scala
        val start = 1
        val end = 11
        val step = 3
        // for循环遍历的时候，会自动去看Range是从哪（start）到哪（end），步长（step）是多少
        for (i <- Range(start, end, step)) {
          println("i = " + i)
        }
    ```

  - 灵活的使用循环守卫来控制步长（推荐使用）

    - 守卫可以写表达式、函数（肯定都是返回Boolean）
    - 【MyIdea】**任何有返回值的都是表达式**，函数有返回值也是表达式，只要注意返回值类型符合环境需求即可，比如守卫需要的是返回Boolean的表达式，如果跟函数，那么这个函数也必须返回Boolean

    ```scala
        for (i <- start to end; if i % step == 1) {
          println("i = " + i)
        }
        
    	// 循环守卫后也可以跟函数
        for (i <- start to end; if f1(i, step)) {
          println("i = " + i)
        }
    
        def f1(n : Int, step : Int): Boolean = {
          n % step == 1
        }
    ```

#### 4.3.2、While循环控制

- 语法和Java一样，需要循环4要素

  ```
  var i = 1 // 循环变量初始化
  while (i < 10) { // 循环条件，是一个返回布尔值的表达式
      println("i = " + i) // 循环体
      i += 1 // 迭代条件
  }
  ```

- 和for循环不同，While循环本身==没有返回值==，即整个While语句的结果是Unit类型的()

- 因为while中没有返回值，所以当要用该语句来计算并返回结果时，就不可避免的使用变量，而变量需要声明在while循环的外部，那么就等同于循环的内部对外部的变量造成了影响，==所以不推荐使用==，而是推荐使用for循环。

#### 4.3.3、do-While循环控制

- 语法和Java一样，也是需要循环4要素，和While不同点在于do-While至少执行一次，While可能不执行

  - While是问你还不还钱，不还就打，打到你还钱
  - do-While是上来就打你一顿，再问你还不还钱，不还再打，打到你还钱

  ```
  var i = 1 // 循环变量初始化
  do {
      println("i = " + i) // 循环体
      i += 1 // 迭代条件
  } while (i < 10) // 循环条件
  ```

- 和While一样，没有返回值，所以不推荐使用

#### 4.3.4、多重循环控制

- 将一个循环放在另一个循环体内，就形成了嵌套循环。其中for，while，do-while均可以作为外层循环和内层循环
  - 建议一般使用2层，最多不要超过3层
- 实质上，嵌套循环就是把内层循环当成外层循环的循环体。当只有内层循环的循环条件为false时，才会完全跳出内层循环，才可结束外层的当次循环，开始下一次的循环。
- 设外层循环次数为m次，内层为n次，则内层循环体实际上需要执行m * n次。

#### 4.3.5、循环的中断

- 由于break和continue并不是对象的方式来解决中断，所以Scala内置控制结构特地去掉了break和continue，为了更好的适应函数化编程，推荐使用函数式的风格解决break的功能，而不是一个关键字。
- break使用break()替代，记住需要使用breakable接收整个循环，避免抛出异常中断整个程序
- continue使用循环守卫替代

```scala
import util.control.Breaks._ // 需要导入
object BreakDemo {
  def main(args: Array[String]): Unit = {
    var n = 10
    /*
    【源码】def breakable(op: => Unit) {
             try {
               op
             } catch {
               case ex: BreakControl =>
                 if (ex ne breakException) throw ex
             }
           }
   1. breakable是一个高阶函数，将一段逻辑代码作为参数传给另外一个方法，这个函数称之为高阶函数
   2. breakable可以接收一个参数op : () => Unit，op表示一个函数，该函数没有形参，所以省略()，且没有返回值
   3. 可以直接将一段代码传入给breakable，这种现象叫控制抽象
   4. 函数的参数列表声明可以使用大括号来代替小括号，但是使用{}看起来更习惯
   5. 在breakable函数中，它catch异常，因此我们的break()就不会异常中断
     */
    breakable {
      while (n <= 20) {
        println("n=" + n)
        n += 1
        // 当 n == 18 时，就break
        if (n == 18) {
         // Scala中没有break关键字，break()是一个方法，直接抛出一个异常，如果没有处理，直接会中断整个程序
         // 【源码】def break(): Nothing = { throw breakException }
          break() // Nothing
        }
      }
    }
    printf("go on")
  }
}
```

## 5、函数式编程基础

- 函数式编程授课顺序：函数式编程基础 -> oop-> 函数式编程高级
  - 在Scala中，函数式编程和面向对象编程融合在一起，学习函数式编程式需要oop的知识，同样学习oop需要函数式编程的基础，所以先学函数式编程和oop的交集部分：函数式编程基础

### 5.1、概念说明

- 在Scala中，方法（method）和函数（function）几乎可以等同（比如他们的定义、使用、运行机制都一样的），只是函数的使用方式更加的灵活多样（方法转函数）

```scala
  def main(args: Array[String]): Unit = {

    // 在Scala中, 方法的使用方式，需要创建有一个对象实例才能调用方法
    val dog = new Dog
    val res = dog.sum(1, 2)
    println("res=" + res)

    /*
      将方法转换成函数
      说明
        1. 表示将dog.sum方法转成函数赋给变量f1
        2. _表示把sum的地址交给f1，f1就是一个函数
        3. 根据参数的个数不同，对应不同的函数类型，f1有两个形参，所以f1的类型是function2
     */
    val f1 = dog.sum _
    println("f1的类型=" + f1)
    // 调用函数，和调用方法类似
    println(f1(5, 6))

    // 也可以直接定义函数，和方法很相似，=换成=>以示区别
    val sum2 = (n1: Int, n2: Int) => {
      n1 + n2
    }
    println("sum2的类型=" + sum2)
    println(sum2(10, 9))
  }
}

class Dog {
  // 方法
  def sum(n1: Int, n2: Int): Int = {
    n1 + n2
  }
}
```

- ==_表示把方法的地址赋值给变量==，否则如果没有_，就是平常的使用方式，把方法调用的结果赋值给变量
  - 其实==函数在底层是一个地址==，调函数的时候会找这个地址，然后把代码块调出来一句一句执行（C的函数指针）
- 函数式编程是一种编程范式，它属于结构化编程的一种，主要思想是把运算过程尽量写成一系列嵌套的函数调用。函数式编程中，将函数也当做数据类型（上述的function2）或者说把函数当做一等公民（最基本的编程单位），因此可以接受函数当作输入（参数）和输出（返回值）。（增强了编程的粒度）
  - 比如：在Scala当中，函数是一等公民，像变量一样，既可以作为函数的参数使用，也可以将函数赋值给一个变量，或者直接把一个匿名函数作为参数传递给另一个函数，==函数的创建不用依赖于类或者对象==，所以函数的形式就变得非常多样化；而在Java当中，方法的创建则要依赖于类、抽象类或者接口
- ==函数和方法本质上没有区别==，只是形式上有点变化，使用环境不一样，身份就不一样（家庭、学校），使用在函数式编程就是函数、使用在oop就是方法，而且**函数式编程还和面向对象编程融合在一起**

### 5.2、函数/方法的声明

#### 5.2.1、方法声明：def

```scala
// 方法声明关键字为def [definition]
def 方法名 ([参数名: 参数类型], ...)[[: 返回值类型] =] {
	语句...
	[return] 返回值 // 没有return，默认以执行到最后一行的结果作为返回值
}
```

- 返回值形式有三种：

  - 【: 返回值类型 =】：明确有返回值类型，返回值必须和该类型匹配

    - 如果明确返回值类型为Unit，即使有return（不管后面跟的啥），都是返回()（这点不报错比较奇怪）

  - 【=】：类型推断，根据返回值来自动推断类型

    - 推荐使用类型推断，源代码也是使用类型推断，类型一致就是那个类型，不一致就是Any

    - 如果函数明确使用return，那么函数返回就不能使用自行推断了，必须使用【: 返回值类型 =】

      - 有一种情况：需要使用return结束方法，这时候也不能使用类型推断，必须指明返回值类型，如果此时不确定返回值类型，可以指定类型为Any

        ```scala
          def getAge(pwd: String): Any = {
            if (!pwd.equals(this.pwd)) {
            	println("你无权查看..")
            	return
              // return new Exception("你无权查看..")
            }
            return this.age
          }
        ```

    - 总结：==无法使用类型推断：return、递归==

    - 如果明确方法无返回值或不确定返回值类型，那么返回值类型可以省略，即使用类型推导，或声明为Any。推荐使用类型推导，因为不确定返回值类型，默认返回值类型就为Any。

      ```scala
        def f1(s: String) = {
          // 不确定返回值类型                
          if (s.length >= 3) s + "123"
          else 3
        }
      
        def f2(s: String): Any = {
          if (s.length >= 3) s + "123"
          else 3
        }
      ```

  - 【（空的，啥也不写）】：表示返回值类型就是Unit，即使有return，也是返回()

- 特殊写法

  ```scala
  def f1 = "venassa"
  // 等价于
  def f1(): String = {
      return "venassa"
  }
  /*
    Scala 遵循能简化就简化的原则。
        1. 没有形参，可以省略()
        2. 返回字符串，可以省略: String
        3. 以最后一句作为返回，可以省略return
        4. 只有一句代码，可以省略{}
    注意，不是变量，还是函数，需要开栈
  */
  ```

#### 5.2.2、方法的注意事项

- 如果方法没有形参，调用时可以不带()

  ```scala
    def main(args: Array[String]): Unit = {
      sayOk 	// 方法如果没有形参，调用时可以不带()
      sayHi() // 函数不管怎样调用时都得带()，否则只是个变量
    }
  
    def sayOk(): Unit = {
      println("sayOk")
    }
  
    val sayHi = () => {
      println("sayHi")
    }
  ```

- 在声明形参时，可以直接赋默认值，这时调用方法时，如果没有指定实参，则会使用默认值。如果指定了实参，则实参会覆盖默认值。

  ```scala
    def main(args: Array[String]): Unit = {
      // 调用时如果不传递，则是默认值tom，如果传递了，则以给定的值为准
      sayHello()        // tom hello
      sayHello("jack")  // jack hello
    }
  
    // name: String = "tom"表示给name一个默认值"tom"
    def sayHello(name: String = "tom"): Unit = {
      println(name + " hello")
    }
  ```

- 如果存在多个参数，每一个参数都可以设定默认值，那么这个时候，传递的参数到底是覆盖默认值，还是赋值给没有默认值的参数，就不确定了（默认按照声明顺序即从左到右）。在这种情况下，可以采用带名参数，指定覆盖某个形参的默认值：形参=值。

  ```scala
    def main(args: Array[String]): Unit = {
      // 全部使用给定默认值
      mysqlCon()
      // 从左到右，依次覆盖add和port的默认值（注意类型必须匹配），剩下还是使用给定的默认值
      mysqlCon("127.0.0.1", 6666)
      // 使用带名参数，指定覆盖port的默认值
      mysqlCon(port = 6666)
    }
  
    def mysqlCon(add: String = "localhost", port: Int = 3306,
                 user: String = "root", pwd: String = "root"): Unit = {
      println("add = " + add)
      println("port = " + port)
      println("user = " + user)
      println("pwd = " + pwd)
    }
  
  // 判断题
  def f(p1: String = "v1", p2: String ) {
      println(p1 + p2);
  }
  f("v2" )  // (×) 因为：按照从左到右顺序匹配 v2会覆盖p1，但是p2没有赋值，因此错误
  f(p2="v2") // (√) 正确：p1有默认值, p2使用带名参数指定实参，所有两个形参都有值，因此正确
  ```

- 方法的形参默认是val的，因此不能在方法中进行修改

  ```scala
  def test(n1 : Int): Unit = {
      n1 += 1 // 编译错误 (×)Reassignment to val
      // 比如在递归中，我们都是f(n - 1)，而不是n--或n-=1再f(n)
  }
  ```

- 支持可变参数，Java是int ... args，Scala是args: Int*

  ```scala
  /*
    1. Java是int ... args，Scala是args: Int*
    2. Java的可变参数是数组，Scala的可变参数是一个序列集合Seq[T]，可通过for循环遍历各个值
    3. 同Java一样，一个函数只能有一个可变参数，且如果有多个参数，可变参数必须放在形参的最后
  */
  def sum(n: Int, args: Int*) = {
      var sum = n
      for (i <- args) {
          sum += i
      }
      sum
  }
  ```

- Scala语法中==任何的语法结构都可以嵌套其他语法结构==（灵活），即：函数/方法中可以再声明/定义函数/方法，类中可以再声明类（oop再说，这个叫嵌套类）。

  ```scala
    /*
    注意几点细节：
    	1. 嵌套的方法在底层是 方法名$1()..
    	2. 依旧遵守就近原则
    	3. 作用域还是在一对{}内
    	4. 遵守顺序控制，方法也是前向引用，即方法声明了才能使用
    */
    def main(args: Array[String]): Unit = {
      def sayOk(): Unit = { // 底层源码为sayOk$1()
        println("sayOk~")
  
        def sayOk(): Unit = { // 底层源码为sayOk$2()
          println("sayOk~~")
        }
  
        sayOk() // 调用的是内部的sayOk，即底层sayOk$2()，遵守就近原则.
      }
  
      sayOk() // 调用的是底层sayOk$1()
  
      /*
      底层源码
      public void main(final String[] args) {
          this.sayOk$1();
      }
      
      private final void sayOk$1() {
          Predef$.MODULE$.println((Object)"sayOk~");
          this.sayOk$2();
      }
      
      private final void sayOk$2() {
          Predef$.MODULE$.println((Object)"sayOk~~");
      }
       */
    }
  ```

#### 5.2.3、函数声明：val

```scala
val 函数名 = ([参数名: 参数类型], ...) => {
    语句...
    返回值
}
```

- 函数的类型是functionx，x表示形参个数

- 固定写法=>，不能写返回值类型，默认使用类型推断

- 不能写return，默认以执行到最后一行的结果作为返回值

- 调用时，函数必须加上()，就算没有形参也得加上()，否则不执行，认为是变量

  ```scala
  val f = () => "world"
  println(f)   // <function0>
  println(f()) // world
  ```

- 方法转函数

  ```scala
    def main(args: Array[String]): Unit = {
      val f = say _
      println(f())
    }
  
    def say() = println("hello")
  ```

- 不用太过纠结于函数和方法，本质都是一样的

#### 5.2.4、过程

- 将函数的返回类型为Unit的函数称之为procedure[过程]，如果明确函数没有返回值，那么可以省略=

  ```scala
  // Idea自动代码补全功能，虽然会自动加上Unit，但是考虑到Scala语言的简单，灵活，最好不加
  def f() {
      println("hello world")
  }
  ```

### 5.3、函数/方法的调用机制

![1546964743920](images/1546964743920.png)

- 当一个方法A执行过程中需要跳转到另一个方法B，会有个保护现场的机制，保护现场的作用是保留地址，会在开辟B栈的时候把这个地址带过去（即所有函数的调用默认会带一个地址传给下一个栈），拥有这个地址将来在B方法执行完时（弹栈），才能从B栈返回A栈，返回的时候才知道返回到哪。

### 5.4、递归调用

- 一个函数/方法在函数/方法体内又调用了本身，我们称为递归调用

- 函数递归需要遵守的重要原则（总结）:
  - 程序执行一个函数时，就创建一个新的受保护的独立空间（新函数栈）
  - 每个栈的（基本数据类型）数据是独立的，即函数的局部变量是独立的，不会相互影响，但是引用数据除外
  - **递归必须向退出递归的条件逼近**，否则就是无限递归，死龟了:) 
  - 当一个函数执行完毕，或者遇到return，就会返回，遵守谁调用，就将结果返回给谁（根据返回地址返回）。

- 注意事项：递归函数未执行之前是无法推断出来结果类型，所以在使用时必须指定明确的返回值类型（不能是Any）

  ```scala
    // 递归不能使用类型推断，必须明确指定类型
    def f(n: Int) = {
      if (n <= 0) 1 else n * f(n - 1) 
      // 问题出在f(n-1)，编译器没那么强大，没法确定将来到底返回什么类型，所以不允许使用类型推断
    }
    // 返回值类型改成Any也是错误的，这边编译器不敢确定你到底是什么类型，不允许你用Any，所以Any也不行
    def f(n: Int): Any = {
      if (n <= 0) 1 else n * f(n - 1) 
    }
  ```

- 【MyIdea】递归规律

  ```scala
  def dg(n: Int): Int = { // 使用返回值或形参，传递每次调用递归的结果
      if (退出递归条件) {
          // 特殊的、最直接的结果，往往由该结果推出退出递归的条件
      } else {
          // 一般规律，往往涉及其他dg(n - 1)
          // 注意递归必须向退出递归的条件逼近
      }
      // 由底层调用机制可知，如果有后处理，从最里层开始执行
  }
  ```

- 练习

  ```scala
  // 斐波那契数
  // 请使用递归的方式，求出斐波那契数1,1,2,3,5,8,13...给你一个整数n，求出它的斐波那契数是多少？
    def fbnq(n: Int): Int = {
      if (n == 1 || n == 2) 1
      else fbnq(n - 2) + fbnq(n - 1)
    }
  
  // 猴子吃桃子问题
  // 有一堆桃子，猴子第一天吃了其中的一半，并再多吃了一个！以后每天猴子都吃其中的一半，然后再多吃一个。当到第十天时，想再吃时（还没吃），发现只有1个桃子了。问题：最初共多少个桃子？ 1534【逆推】
    def hzct(n: Int): Int = {
      if (n == 10) 1
      else (hzct(n + 1) + 1) * 2
    }
  
  // 计算字符串中所有字母的Unicode代码（toLong方法）的乘积
    def getU(s: String): Long = {
      // 如果s长度 == 1 直接返回对应的码值
      if (s.length == 1) s.charAt(0).toLong // s.charAt(0) --> s(0)
      // //如果s的长度大于1，等于第1个字符对应码值乘以后面的所有字符码值
      // s.drop(1)表示的含义是去掉第一个字符的其它部分
      else s.charAt(0).toLong * getU(s.drop(1))
    }
  
  // 计算x的n次方
  // 难点，就是去确定方法的形式
    def mi(x: Int, n: Int): Double = {
      if (n == 0) 1.0
      else if(n > 0) x * mi(x, n - 1)
      else 1.0 / mi(x, -n)
   }
  ```

### 5.5、惰性函数（优化）

- 虽然大数据性能很强，有很多很快的计算框架，Spark，Flink等等，但这并不意味着它快你就要死命让它跑。而在实际中有个问题是，可能你大数据计算了很久，但是用户可能都不看一眼，你就白白耗费了计算机的运力，做无用功，而且当用户量大时，将会耗费大量的运力，且对Spark压力也很大。--> 这时候就需要优化，延时加载，懒加载

- 原理示意图

  ![1547046756569](images/1547046756569.png)

- 把要计算的数据、以及将来计算要调用的函数地址保存到集合缓冲中，将来才能知道这个计算需要和什么函数关联。那什么时候才会触发计算呢？真正用到结果的时候，（快速在缓冲中找到该数据和函数地址），才会触发函数计算。这样的好处是快速计算、节省运力

  >在开发中就会知道，只要是优化，基本上就会用到缓冲，或者一级缓冲二级缓冲这种方式

- 惰性计算（尽可能延迟表达式求值）是许多函数式编程语言的特性。惰性集合在需要时提供其元素，无需预先计算它们，这带来了一些好处。首先，可以==将耗时的计算推迟到绝对需要的时候==。其次，可以创造无限个集合，只要它们继续收到请求，就会继续提供元素。函数的惰性使用能够得到更高效的代码。Java并没有为惰性提供原生支持（Java比较经典的懒加载是单例模式的懒汉式），Scala为惰性提供原生支持。

- 当函数返回结果被声明为lazy时，函数的执行将被推迟，直到我们==首次使用该结果，函数才会执行==。这种函数我们称之为惰性函数，在Java的某些框架代码中称之为懒加载（延迟加载）。

  ```scala
    def main(args: Array[String]): Unit = {
      lazy val res = sum(1, 1)
      println("其他代码...")
      // 没使用结果res时，并不会调用sum()
      println("res = " + res)
      /*
        输出结果：
          其他代码...
          sum函数被调用了
          res = 2
       */
    }
    // 假设sum()是计算量很大的函数
    def sum(n1: Int, n2: Int) = {
      println("sum函数被调用了")
      n1 + n2
    }
  ```

- 注意事项：

  - ==lazy只能修饰val类型的变量==，因为Scala只允许一个线程去计算得出这个结果，保证计算的时候不能有并发的行为，如果是var类型就有可能有并发的问题。

  - 不但是在调用函数时，给函数结果加了lazy，会导致函数的执行被推迟，我们在声明一个变量时，如果给val变量声明了lazy，那么变量值的分配也会被推迟。 

    ![1547046430635](images/1547046430635.png)

  - 如果调用的函数内，还调用了其他的函数，那么这些函数也会被延迟加载（联动）

### 5.6、异常处理

- 我们将来的重点任务是计算，对异常的处理要求不是很高，把老师讲的这几点掌握就足够了

  ```scala
      /*
       异常处理的说明
         1.处理结构还是try-catch {case ....}-finally
         2.case e: Exception 捕获的异常的类型
         3. => 后面是处理代码
         4. => 后面到下一个case之间的异常处理代码会当做一个整体
         		可以使用{}括起来，也可以不写，不写也会当做一个整体
         5.在Scala中，异常捕获的顺序不是非常的严格，把范围大的异常写到前面，也不会报错，但不推荐
       */
      try {
        val i = 10 / 0
        println("i = " + i)
      } catch {
        // 由于在不用的case块中，所以异常变量名可以一样
        case e: ArithmeticException =>
          println("异常处理的代码...")
          println("异常信息：" + e.getMessage)
          println("异常处理的代码...")
        // 如果需要捕获多个不同的异常，可以继续写case...  
        case e: Exception => println("异常信息：" + e.getMessage)
        // 如果把Exception写在前面，那么只会捕获Exception，不会捕获ArithmeticException
      } finally {
        println("资源的释放或关闭")
      }
      println("程序继续执行...")
  ```

- 我们将可疑代码封装在try块中。在try块之后使用了一个catch处理程序来捕获异常。如果发生任何异常，catch处理程序将处理它，程序将不会异常终止

- Scala的异常的工作机制和Java一样，但是Scala没有checked(编译期)异常，即==Scala没有编译时异常==这个概念，异常都是在运行的时候捕获处理

- 用throw关键字，抛出一个异常对象。所有异常都是Throwable的子类型。==throw表达式的类型就是Nothing==，因为Nothing是所有类型的子类型，所以throw表达式可以用在需要类型的地方

  ```scala
    def main(args: Array[String]): Unit = {
      try {
        val res = ex() // 一旦抛出异常，必须捕获，否则程序会异常中断
        println("代码1...")
      } catch {
        case e: Exception => println("异常信息：" + e.getMessage)
      }
      println("代码2...")
    }
    def ex(): Nothing = {
      throw new Exception("")
    }
  ```

- 在Scala里，借用了模式匹配的思想来做异常的匹配，因此，在catch的代码里，是一系列case子句来匹配异常。（前面案例可以看出这个特点，模式匹配我们后面详解），当匹配上后 => 有多条语句可以换行写，类似Java的switch case x: 代码块..

- 异常捕捉的机制与其他语言中一样，如果有异常发生，catch子句是按次序捕捉的。因此，在catch子句中，越具体的异常越要靠前，越普遍的异常越靠后，==如果把越普遍的异常写在前，把具体的异常写在后，在Scala中也不会报错==，但是这样是非常不好的编程风格，尽量避免这样的写法

- finally子句用于执行不管是正常处理还是有异常发生时都需要执行的步骤，这点和Java一样。

- Scala提供了throws关键字来声明异常。可以使用方法定义声明异常。它向调用者函数提供了此方法可能引发此异常的信息。 它有助于调用函数处理并将该代码包含在try-catch块中，以避免程序异常终止。在Scala中，可以使用throws注释来声明异常

  ```scala
    def main(args: Array[String]): Unit = {
      ex()
    }
    @throws(classOf[NumberFormatException]) // 等同于NumberFormatException.class
    def ex()  = {
      "abc".toInt
    }
  ```

### 5.7、初步了解高阶函数

- 高阶函数需要传递一个函数时，把方法传进去也可以（会转成函数），本质是一样的

```scala
    def main(args: Array[String]): Unit = {
        // 需求：打印从n到0的数字
        val res1 = 1 to 10
        println("res1 = " + res1) // res1 = Range(1, 2, 3, 4, 5, 6, 7, 8, 9, 10)
        val res2 = res1.reverse
        println("res2 = " + res2) // res2 = Range(10, 9, 8, 7, 6, 5, 4, 3, 2, 1)

        val f = (n: Int) => {
          println(n)
        }
        /*
          foreach是一个高阶函数：foreach[(Unit) U](f: Int => U)
            foreach可以接受一个 (Int) => Unit 函数
            foreach(f(_))表示会去遍历res2的每一个元素，然后传递给f(_)
            在Scala规定，如果接收的只有一个参数，且类型可以确定，则可以省略（_）
         */
        // res2.foreach(f(_))
        // res2.foreach(println(_))
        res2.foreach(println)
    }
```

```scala
    def main(args: Array[String]): Unit = {
        // 需求：编写一个for循环，计算字符串中所有字母的Unicode代码（toLong方法）的乘积
        val str = "Hello"

        // 方式1：传统方式
        var res1 = 1L
        val f = (c: Char) => {
          res1 *= c.toLong
        }
        str.foreach(f)

        // 方式2：传入一个匿名函数给foreach
        var res2 = 1L
        str.foreach((c: Char) => {
          res2 *= c.toLong
        })

        /*
           方式3：对方式2的简化
           只有一个形参，且该形参类型确定，因此(c: Char) => 可以省略
           且c在函数体里只出现了一次，c就可以变成_
           函数体只有一句话，所以{}可以省略
         */
        var res3 = 1L
        str.foreach(res3 *= _.toLong)
   }
```

## 6、面向对象编程（基础）

- 张老太养了只猫猫：一只名字叫小白，今年3岁，白色。还有一只叫小花，今年10岁，花色。请编写一个程序，当用户输入小猫的名字时，就显示该猫的名字，年龄，颜色。如果用户输入的小猫名错误，则显示张老太没有这只猫猫。
- 问题：为什么要有类
  - 因为猫有三种属性 名字(String)，年龄(Int)，颜色(String)，类型不一样，需要管理 
  - 猫有行为(cry, cal,  run)，能够对数据进行封装和处理，完成功能
  - 为了完成==对不同数据的管理==（属性），同时完成==对数据的封装和操作==（方法），引出了新的数据类型 => 类
- Scala语言是面向对象的（纯度很高的oo） c++ => java => scala
  - Java是面向对象的编程语言，由于历史原因，Java中还存在着非面向对象的内容，比如基本数据类型int、char等、以及static、null、break、continue
  - Scala语言来自于Java，所以天生就是面向对象的语言，而且老马是个有洁癖的人，把不是面向对象的全部去掉，所以Scala是纯粹的面向对象的语言，即在Scala中，**一切皆为对象**。 

```scala
object CatDemo {
  def main(args: Array[String]): Unit = {
    val cat = new Cat
    // 底层实际调用的是 name_$eq("小白")
    cat.name = "小白"
    // 底层实际调用的是 name()
    println(cat.name)
  }
    
  // 底层源码  
  public void main(final String[] args) {
    final Cat cat = new Cat();
    cat.name_$eq("小白");
    Predef$.MODULE$.println((Object)cat.name());
  }
}
// 默认Cat在底层就是public，不能加public，加了反而报错
class Cat {
  // Java调用属性则是真的对属性进行操作，而【Scala调用属性，本质调的是方法】
  /*
    定义一个属性name，在底层会默认生成两个方法（类似getter、setter）
        public String name() --> getter
        public void name_$eq(final String x$1) --> setter
        所以在Scala中全是方法的操作，不会出现什么.属性的操作！
    var name: String = _ 在底层是 【private】 String name
   */
  // 在Scala中类的属性，必须显示初始化：_或具体值
  var name: String = _
}

// 底层源码
public class Cat {
    private String name;

    public String name() {
        return this.name;
    }
   
    public void name_$eq(final String x$1) {
        this.name = x$1;
    }
}
```

- 通过反编译可知，==Scala的类默认就是public==，不需要再声明为public（Scala也没有public关键字）
- 一个Scala源文件中可以包含多个类，而且默认都是public

### 6.1、属性（基础）

- 属性的定义语法同变量：[访问修饰符] var | val 属性名称 [：类型] = 属性值

  - private var xxx --> 默认生成 private xxx()、private xxx_$eq()
  - private val xxx --> 默认生成 private xxx()
  - var xxx --> 默认生成 public xxx()、public xxx_$eq()
  - val xxx --> 默认生成 public xxx()

- 形式上看 ==对象.属性== 是直接访问属性，其实==底层仍然是访问对应的getter和setter==，所以目前很多新的框架，在进行反射时，也支持对属性的直接反射

- Scala中声明一个属性，必须显示的初始化，然后根据初始化数据的类型自动推断，属性类型可以省略

  - 如果赋值为null，则一定要加类型，否则该属性的类型就会被类型推断为Null类型

    ```scala
    def main(args: Array[String]): Unit = {
      val cat = new Cat
      println(cat.name == null)   // true 只不过name是String的null
      println(cat.color == null)  // true color是Null类型的null
    }
    class Cat {
      var name: String = _
      var color = null
    }
    ```

  - 如果在定义属性时，暂时不需要赋值，也可以使用符号_让系统分配默认值

    - _只能给属性赋值，不能给变量赋值

    - ==_只能给var类型的属性赋值==，不能给val类型赋值，因为val只能赋值一次，不能草率地赋一个默认值

    - 编译器==可以根据初始化数据自动推断属性的类型==，但是==使用_给属性赋值时，必须指定类型==，否则编译器不知道该给属性赋什么样的默认值：

      |        类型         | _ 对应的值 |
      | :-----------------: | :--------: |
      | Byte Short Int Long |     0      |
      |    Float Double     |    0.0     |
      | String 和 引用类型  |    null    |
      |       Boolean       |   false    |

### 6.2、创建对象

- 基本语法：val | var 对象名 [：类型] = new 类型()

- 如果我们不希望改变对象的引用即内存地址，应该声明为val性质的，否则声明为var，老马推荐使用val，因为一般来说，在程序中，我们只是改变对象属性的值，而不是改变对象的引用。

- Scala在声明对象变量时，可以根据创建对象的类型自动推断，所以类型声明可以省略，但是如果==要使用多态==，即父类引用指向子类对象，==就必须指定类型==，否则由于类型推断，默认就认为是new的类型

  ```scala
    def main(args: Array[String]): Unit = {
      val worker = new Worker // worker就是Worker类型
      // val emp = new Worker emp还是Worker类型，因为类型推断，默认就认为是new的类型
      
      // 要使用多态，就必须指定类型
      val emp: Emp = new Worker // 此时emp就是Emp类型
    }
    class Emp
    class Worker extends Emp
  ```

### 6.3、对象内存布局

- 由于Scala底层运行的时候还是基于JVM跑的，所以Scala的对象在内存中的存在形式跟Java完全一样

  ![1547086165747](images/1547086165747.png)

### 6.4、构造器

- Scala构造器作用是完成对新==对象的初始化==，构造器没有返回值
  - 不是创建对象，创建对象是在堆中分配空间，构造器只是完成对象的初始化工作
- Scala类的构造器包括：一个主构造器和多个辅助构造器（支持重载）

#### 6.4.1、主构造器

- 主构造器的声明直接放置于类名之后

- ==主构造器会执行类定义中的所有语句，底层是把类中写的语句放到主构造器中==

  ```scala
  class Person(pName: String, pAge: Int) { // 主构造器
    // 这里pName不能取名为name，不像java中可以this.name = name
    var name = pName
    var age = pAge
    say
    def say = println(s"name = $name age = $age")
    name = "jack"
    age += 1
    say
  }
  // 底层
  public class Person {
      private String name;
      private int age;
      
      public String name() { return this.name; }
      
      public void name_$eq( final String x$1) { this.name = x$1;}
      
      public int age() { return this.age; }
      
      public void age_$eq(final int x$1) { this.age = x$1; }
      
      public void say() { ... }
      // 把类定义中的语句放到主构造器中
      public Person(final String pName, final int pAge) {
          this.name = pName;
          this.age = pAge;
          this.say();
          this.name_$eq("jack");
          this.age_$eq(this.age() + 1);
          this.say();
      }
  }
  ```

- 如果主构造器无参数，可省略()，构建对象时调用的构造方法的()也可以省略

- 如果想让主构造器变成私有的，可以在()之前加上private，这样用户不能直接通过主构造器来构造对象了

  ```scala
  class Person private() { }
  ```

#### 6.4.2、辅助构造器

- 辅助构造器名称为this（这个和Java是不一样的），多个辅助构造器通过不同参数列表（个数、类型、顺序）进行区分，在底层就是构造器重载

- ==辅助构造器无论是直接或间接，最终都一定要调用主构造器==，执行主构造器的逻辑，而且需要放在==第一行==，这点和Java一样，Java中一个构造器要调用同类的其它构造器，也需要放在第一行

  - 因为辅助构造器不能调用父类构造器，只能让主构造器在class SonClass extends FatherClass这条线上去调用父类构造器，完成父类的初始化

  ```scala
  object ConstructorDemo {
    def main(args: Array[String]): Unit = {
      val person1 = new Person("tom", 23)
      person1.show
      /*
        调用主构造器
        调用辅助构造器this(name: String, age: Int)
        name = tom age = 23
       */
      val person2 = new Person(18)
      person2.show
      /*
        调用主构造器
        调用辅助构造器this(name: String, age: Int)
        调用辅助构造器this(age: Int)
        name = jack age = 18
       */
    }
  }
  
  class Person {
    var name: String = _
    var age: Int = _
  
    def show = println(s"name = $name age = $age")
  
    println("调用主构造器")
  
    def this(name: String, age: Int) {
      this // 直接调用主构造器
      println("调用辅助构造器this(name: String, age: Int)")
      this.name = name
      this.age = age
    }
  
    def this(age: Int) {
      this("jack", age) // 间接调用主构造器
      println("调用辅助构造器this(age: Int)")
    }
  }
  ```

- 辅助构造器的声明和主构造器的声明不能一致，因为底层都是生成构造器

### 6.5、属性（高级）

- Scala类的主构造器的形参未用任何修饰符修饰，那么这些形参就只是局部变量

- 如果参数使用val关键字声明，那么Scala会将参数作为类的私有的只读属性使用

  ```scala
  class Person(val name: String)
  // 底层源码
  public class Person {
      private final String name;
      // 默认生成name() --> getter
      public String name() { return this.name; }
      
      public Person(final String name) { this.name = name; }
  }
  ```

- 如果参数使用var关键字声明，那么那么Scala会将参数作为类的成员属性使用，并会提供属性对应的xxx()[类似getter]/xxx_$eq()[类似setter]方法，即这时的成员属性是私有的，但是可读写

  ```scala
  class Person(var name: String)
  // 底层源码
  public class Person {
      private String name;
      // 默认生成name() --> getter
      public String name() { return this.name; }
      // 默认生成name_$eq() --> setter
      public void name_$eq(final String x$1) { this.name = x$1; }
      
      public Person(final String name) { this.name = name; }
  }
  ```

- **Scala对象对属性的操作，本质上是对方法的操作**

  ```scala
      val person = new Person("jack")
      // 这里调用对象的name属性，其实并不是属性，而是方法，因为方法无参数，所以省略了小括号
      // 感觉和调用属性一样，这体现了Scala语言访问一致性
      println(person.name) // person.name()
      person.name = "tom"  // person.name_$eq("tom)
  ```

- JavaBeans规范定义了Java的属性是像getXxx()和setXxx()的方法。许多Java工具（框架）都依赖这个命名习惯。为了Java的互操作性。将Scala字段加@BeanProperty时，这样会自动生成规范的setXxx/getXxx方法。这时可以使用对象.setXxx()和对象.getXxx()来调用属性。

  - 给某个属性加入@BeanPropetry注解后，会生成getXxx()和setXxx()，而且对原来底层自动生成的xxx()，xxx_$eq()方法，没有冲突，二者可以共存。

  ```scala
    def main(args: Array[String]): Unit = {
      val person = new Person("jack")
      person.name = "tom"  // person.name_$eq("tom)
      println(person.name) // person.name()
  
      person.setName("jack") // person.setName("jack")
      println(person.getName)// person.getName()
    }
    import scala.beans.BeanProperty
    class Person(@BeanProperty var name: String)
  ```

### 6.6、对象的创建流程（面试）

- 加载.class（本类和父类的.class）
- 在堆中给对象分配（开辟）空间 --> 创建对象
- 调用父类的主构造器和辅助构造器完成对父类的初始化
- 调用本类的主构造器和辅助构造器完成对本类的初始化 --> 对象初始化
- 将对象在堆中的地址（对象空间的内存地址）赋给引用变量

## 7、面向对象编程（中级）

### 7.1、包

- package 包名，==打包的本质就是创建和包名一致的文件夹来保存.class文件==

- 生成的字节码文件就和包名一致，根据路径动态地生成字节码的路径

  - Java的.java和.class文件的存储路径必须和包名一致

  - Scala的.scala文件的存储路径可以和包名不一致

  - Scala的.class文件的存储路径必须和包名一致，但是这个工作由编译器完成

    ```scala
    /*
    	com.yes.pkg 下创建了 Person.scala
    	原本是 package com.yes.pkg，现在修改为package com.yes.pkg100 并不会报错
    	原因：Scala的编译器会将Scala中的包编译成符合Java语法规则的包结构
    	即编译器会根据包名来创建对应的文件目录，并将对应的.class文件存放到对应的目录中
    	所以编译后的Person.class文件保存在com/yes/pkg100路径下
    	
    	运行的时候使用的是.class文件，所以如果导包，且你的源码即.scala文件和字节码.class文件不在一个路径下，那么import的是.class文件的目录，也即package后的包名
    */
    // package com.yes.pkg
    package com.yes.pkg100
    class Person {}
    ```

#### 7.1.1、包的命名

- 命名规则：只能包含数字、字母、下划线、小圆点.，但不能用数字开头，也不要使用关键字。

  ```
  demo.class.exec1  // 错误，class是关键字
  demo.12a    	  // 包名不能使用数字开头
  ```

- 命名规范：一般是小写字母 + 小圆点，一般是==com.公司名.项目名.业务模块名==

  ```
  com.taobao.bank.order
  com.sina.crm.user
  ```

>做项目经理时，要对git很熟，防止代码被组员完整copy

#### 7.1.2、package

- 打包形式

  - 方式一、传统方式 

    ```
    package com.yes.scala
    ```

  - 方式二、等价第一种方式

    ```
    package com.yes
    package scala
    ```

  - 方式三、像嵌套类那样嵌套使用（包中有包），可以在同一个文件中，将类(class/object)、trait 创建在不同的包中，非常灵活，推荐使用这种方式，很多源代码也是这样使用

    - 尽管可以在同一个.scala文件中，声明多个并列的package，但建议嵌套的pakage不要超过3层

    ```scala
    // 可以在同一个.scala文件中可以同时创建多个包，而且可以在不同包下，创建类
    package com.alibaba {
      object Goal {
        def main(args: Array[String]): Unit = {}
      }
      class MaYun
      package yes {
        class ShaoPeng
      }
    }
    
    package com.tencent {
      class MaHuaTeng
      package yes {
        class ShaoPeng
      }
    }
    ```

    ![1547113155170](images/1547113155170.png)

- 作用域原则：{}体现作用域，Scala的子包可以直接访问父包的内容（类比函数可以访问外部变量）

  - Java子包要使用父包的内容，需要import

  ```scala
  package com.alibaba {
    class MaYun
    package yes {
      object PkgTest extends App {
        val maYun = new MaYun
        println("maYun = " + maYun) // maYun = com.alibaba.yes.MaYun@7e0babb1
      }
    }
  }
  ```

- Scala父包要访问子包的内容时，需要import对应的类

  ```scala
  package com.alibaba {
    class MaYun
    object PkgTest extends App {
      // import位置比较灵活，建议什么时候需要，什么时候引包
      import com.alibaba.yes.ShaoPeng
      val shaoPeng = new ShaoPeng
    }
    package yes {
      class ShaoPeng
    }
  }
  ```

- 就近原则：当子包和父包中有类重名时，默认采用就近原则，如果希望指定使用某个类，则带上包名（即全类名）。

  ```scala
  package com.alibaba {
    class MaYun
    package yes {
      class MaYun
      object PkgTest extends App {
        val maYun = new MaYun
        println("maYun = " + maYun) // maYun = com.alibaba.yes.MaYun@7e0babb1
        val maYun2 = new com.alibaba.MaYun
        println("maYun2 = " + maYun2) // maYun2 = com.alibaba.MaYun@56cbfb61
      }
    }
  }
  ```

- 一般情况下：我们使用相对路径来引入包，只有当包名冲突时，使用绝对路径来处理

  ```scala
  // 方式一
  import scala.beans.BeanProperty
  class Person(@BeanProperty name: String)
  // 方式二 方式一、方式二都是相对路径引入
  class Person(@scala.beans.BeanProperty name: String)
  // 方式三 绝对路径引入，可以解决包名冲突，但是很少使用
  class Person(@_root_.scala.beans.BeanProperty name: String)
  ```

#### 7.1.3、包对象及其底层分析

- 包可以包含类、对象和特质trait，但不能包含函数/方法或变量的定义。这是Java虚拟机的局限。为了弥补这一点不足，scala提供了包对象的概念来解决这个问题。

  ```scala
  package com.scala {
    // 每个包都可以有一个包对象。你需要在父包(com.scala)中定义它，且名称与子包一样。
    package object pkg { // 这个就是com.scala.pkg对应的包对象
      val name = "jack"
      def f1 = "hello"
    }
  
    package pkg {
      // 因为PkgTest和pkg这个包对象在com.yes.pkg包下，因此也可以使用pkg包对象中定义的内容
      object PkgTest extends App {
        println("name = " + name) // package$.MODULE$.name()
        println(f1)
      }
    }
  }
  ```

- 包对象的底层实现机制分析（重点）

  - 在==父包中创建包对象==后，在==本包下生成==public final class ==package==和public final class ==package$==
    - 为什么在父包中创建包对象呢？因为包对象和包是平级的关系
    - 包对象名称需要和包名一致，一般用来对包的功能补充
    - 每个包最多只有一个包对象，因为生成的包对象的.class都是package和package$，只是分布在不同的包下
  - ==通过package$的静态实例MODULE$完成对包对象中的属性和方法的调用==
  - 【MyIdea】**包对象就是一个伴生对象**，把变量和方法写在包对象中，通过包对象的MODULE$调用

  ![1547122834607](images/1547122834607.png)

#### 7.1.4、包的可见性

- 老马将访问方式分成三大类：
  - 处处可以访问的public --> Scala没有public关键字，==默认即public==
    - 方法默认即public，属性默认底层是private，但是默认生成的xxx()和xxx_$eq()是public，即属性在使用上也是public
  - 只能在本类和伴生对象、以及子类能访问的protected
    - Scala中==protected在编译器层面上控制，只能子类和本类访问==，同包无法访问
    - Java的protected，同包，子类（同包、不同包）都可以访问
  - 本类和伴生对象可以访问的private
    - 本类和伴生对象在本质上（Java）就是一体的
- 虽然访问修饰符有三种，但在底层只有两种访问修饰符：private、public
- 在伴生类中定义的属性、方法：

| 属性修饰符 | 底层属性的修饰符 |  底层生成的方法的修饰符   | 伴生对象 | 子类 | 其他类 |
| :--------: | :--------------: | :-----------------------: | :------: | :--: | :----: |
|  private   |     private      |          private          |    √     |  ×   |   ×    |
|  default   |     private      |          public           |    √     |  √   |   √    |
| protected  |     private      | public（理解为protected） |    √     |  √   |   ×    |

- Scala的属性天然封装，在底层都是private

| 方法修饰符 |     底层方法的修饰符      | 伴生对象 | 子类 | 其他类 |
| :--------: | :-----------------------: | :------: | :--: | :----: |
|  private   |          private          |    √     |  ×   |   ×    |
|  default   |          public           |    √     |  √   |   √    |
| protected  | public（理解为protected） |    √     |  √   |   ×    |

- 注意：==伴生类通过 类.xxx 访问伴生对象的内容，伴生对象通过 对象.xxx 访问伴生类的内容==

- 包的访问权限（表示属性有了限制，同时包也有了限制）

  ```scala
  package com.yes.scala
  class Person {
    /*
      对private[scala]的说明：
        private仍然作用，但是由于增加包访问权限，扩大了访问范围：
          可以在com.yes.scala（该包下的其他类）访问name属性
        同时，还可以进一步扩大访问范围：private[yes]
          表示com.yes及其子包都可以访问name属性
        当然，不止private可以变化，protected也可以，非常灵活
     */
    private[yes] var name: String = _
  }
  ```

#### 7.1.5、包的引入

- java.lang.*、scala包、Predef包默认引入，可以直接使用

- 注意：import包表示当前包下的所有内容可用，但不包括其子包的内容

  ```scala
  import scala._    // scala包的内容不需要引入就可以使用，但是子包的内容需要引入才能使用
  import scala.io._ // _表示 *
  object PkgDemo {
    def main(args: Array[String]): Unit = {
        val name = StdIn.readLine
    }
  }
  ```

- 在Scala中，import语句可以出现在任何地方，并不仅限于文件顶部

  - import语句的作用一直延伸到包含该语句的块末尾。即作用域在一对{}内
  - 这种语法的好处是：在需要时在引入包，缩小import包的作用范围，提高效率。
  - 建议：如果只使用一次，就在哪里使用哪里引包；如果多次（>=3）使用，就在文件头部import

- Java中如果想要导入包中所有的类，可以通过通配符*，Scala中采用_，表示所有

- 如果不想要某个包中全部的类，而是其中的几个类，可以采用选取器{}

  ```scala
  def test(): Unit = {
      import scala.collection.mutable.{HashMap,HashSet}
      var map = new HashMap()
      var set = new HashSet()
  }
  ```

- 如果引入的多个包中含有相同的类，那么可以将类进行重命名进行区分，这个就是重命名

  ```scala
  def main(args: Array[String]): Unit = {
      // scala支持给不同的类，在引入时取别名
      import java.util.{HashMap=>JavaHashMap}
      import scala.collection.mutable.HashMap
      var map = new HashMap() 	  // 此时的HashMap指向的是scala中的HashMap
      var map1 = new JavaHashMap()  // 此时使用的java中hashMap的别名
      // JavaHashMap就是java.utiI.HashMap，而HashMap则对应scala.collection.mutable.HashMap
  }
  ```

- 如果某个冲突的类根本就不会用到，那么这个类可以直接隐藏掉

  ```scala
  // 含义为 引入java.util包的所有类，但是忽略 HahsMap类
  import java.util.{HashMap=>_, _} // 第一个_表示隐藏，第二个_表示其他所有
  import scala.collection.mutable.HashMap
  var map = new HashMap() // 此时的HashMap指向的是scala中的HashMap
  ```

### 7.2、抽象

- 我们在前面去定义一个类时候，实际上就是把一类事物的共有的属性和行为提取出来，形成一个物理模型（模板）。这种研究问题的方法称为抽象。
- 早期的时候认为面向对象编程有4大特性，抽象、封装、继承、多态，后面觉得没必要就把抽象去掉了

### 7.3、封装

- 封装[encapsulation]就是把抽象出的数据/属性和对数据的操作/方法封装在一起，数据被保护在内部，程序的其它部分只有通过被授权的操作（成员方法），才能对数据进行操作。 
- 封装的好处
  - 隐藏实现细节
  - 可以对数据进行验证，保证安全合理
- Scala的属性虽然都是private，但是默认修饰的属性底层生成的xxx()和xxx_$eq是简单的赋值和返回，如果需要对属性赋值进行判断、以及对获取属性设置权限，则需要我们手动进行封装：
  - 将属性进行私有化，则默认生成的xxx()和xxx_$eq也会变成私有的
  - 提供公共的getter和setter，加入业务逻辑

### 7.4、继承

- 和Java一样，Scala也支持类的单继承

- Scala继承的基本语法：class 子类名 extends 父类名

- 继承好处：提高代码复用性；提高代码的扩展性和维护性（父类一改子类全部改）【面试】

  - 当给父类增加属性或者方法后，其子类就自动的继承并能使用了，而且如果父类的方法不适用，子类还能重写改进，所以扩展性提高了

- Scala子类继承了父类所有的属性和方法

  - 子类可以直接访问父类定义为默认或protected的属性（本质是访问对应的xxx()和xxx_$eq）

  - 子类无权访问父类定义为私有的属性，但是子类还是继承了该私有属性

    - 直接调用该私有属性，编译器报Symbol xxx id inaccessible from this place，表示编译器知道你继承了该属性，但是你无权访问；如果编译器报Cannot resolve symbol xxx，则表示你确实没有继承，无法解析。所以子类还是继承了父类所有的属性，方法同理

    - 还可以通过debug代码证明

      ![](images/继承的属性.png)

#### 7.4.1、重写方法

- Scala明确规定，重写一个非抽象方法需要用override修饰符，调用超类的方法使用super关键字

  ```scala
  class Person {
    var name : String = "tom"
    def printName() = println("Person printName() " + name)
  }
  class Emp extends Person {
    // 重写需要显式使用override
    override def printName() {
      println("Emp printName() " + name)
      // 要调用父类的方法，使用super，否则默认为this，死龟
      super.printName()
    }
  }
  ```

#### 7.4.2、类型检查和转换

- Any中定义了isInstanceOf、asInstanceOf方法，所以任何类都可以使用isInstanceOf、asInstanceOf

- 要测试某个对象是否属于某个给定的类，可以用isInstanceOf[T]

  - obj.isInstanceOf[T]就如同Java的 obj instanceof T 判断obj是不是T类型

- 用asInstanceOf[T]将父类引用转换为子类的引用

  - obj.asInstanceOf[T]就如同Java的 (T) obj 将obj强转成T类型。

    ```scala
    class Son extends class Father
    
    val father: Father = new Son 
    val son = father.asInstanceOf[Son] // father并没有强转，是强转后返回的结果是Son类型
    
    val son2 = new Son
    val father2 = son2.asInstanceOf[Father] // 本质还是Son类型
    ```

  - father还是Father类型，**调用asInstanceOf本身并没有强转**，只不过强转后返回的结果son是Son类型

  - father2引用原本（最初）指向堆空间的对象是什么类型（即new的是什么类型），其本质就是什么类型

    - **强转的是引用的类型，但其本质还是new的类型** --> 注意动态绑定，编译看左边，运行看右边，这个时候引用的类型就决定你有什么方法可以调用，编译过了，才看你本质什么类型，有没有覆盖方法！

  - 父类引用要想转换为子类引用，则父类引用必须原本指向子类对象 --> 向下转型

  - 子类引用也可以转换为父类引用 --> 向上转型

    - 参考7.4.4覆写字段的Scala案例

- classOf()获取对象的全类名。

  ```scala
    def main(args: Array[String]): Unit = {
      // 注意：这里使用多态，必须明确指定类型，否则类型推断默认是new的类型  
      val person: Student = new Student()
      val bool = person.isInstanceOf[Student]
      println("bool = " + bool) // bool = true
      // 要想让父类转成子类（向下转型），父类引用必须原先就指向子类对象
      val student = person.asInstanceOf[Student]
      println(student.sayHello)
      println(classOf[Person]) // class com.yes.scala.HelloScala$Person
    }
    class Person {
      def sayHi = "say Hi"
    }
    class Student extends Person {
      def sayHello = "say hello"
    }
  ```

- 类型检查和转换的最大价值在于：可以判断传入对象的类型，然后转成对应的子类对象，进行相关操作，这里也体现出多态的特点。

  ```scala
    def main(args: Array[String]): Unit = {
      val person = new Person
      val worker = new Worker
      val emp = new Emp
  
      say(person)
      say(worker)
      say(emp)
    }
  
    def say(p: Person): Unit = {
      // 不能将p.isInstanceOf[Person]放在最前，否则匹配不了后面的
      if (p.isInstanceOf[Worker]) p.asInstanceOf[Worker].sayHello
      else if (p.isInstanceOf[Emp]) p.asInstanceOf[Emp].sayOk
      else if (p.isInstanceOf[Person]) p.sayHi
      else println("类型错误")
    }
  
    class Person {
      def sayHi = println("say Hi")
    }
  
    class Worker extends Person {
      def sayHello = println("say hello")
    }
  
    class Emp extends Person {
      def sayOk = println("say Ok")
    }
  ```

#### 7.4.3、超类的构造

- 在Java中，创建子类对象时，子类的构造器总是去调用一个父类的构造器（显式或者隐式调用）。

  - Java的子类是可以指定使用父类的哪个构造器完成对父类初始化

- 在Scala中，也是要完成对父类的初始化

  - Scala中父类的构造器不能直接调用，只允许子类在**class Son(...) extends Father(...)**这条线上去调用父类构造器完成父类的初始化，具体说明：
    - 不允许在主构造器中使用super(xxx)，没有这种语法
    - 不允许辅助构造器调用父类构造器，所以辅助构造器第一行必须直接或间接地调用主构造器
  - class Son(name: String) extends Father(name)表示：
    - Son的主构造器得到name参数，然后把name传给Father的构造器Father(name)，完成父类的初始化

  ```scala
    def main(args: Array[String]): Unit = {
      // 需求：在父类中初始化name，在子类中初始化age
      new Son("tom", 20)
    }
  
    class Father(var name: String) {
      var age: Int = _
      println("Father初始化name = " + name)
      def this() {
        this("jack")
      }
    }
  
    // class Son() extends Father { // 在这不是只能调用父类的主构造器，辅助构造器也行
    class Son(sName: String, sAge: Int) extends Father(sName) {
      /*
        class Son(sName: String, sAge: Int) extends Father(sName)的底层：
        public Son(final String sName, final int sAge) {
          super(sName);
          this.age_$eq(sAge)  ;
          ...
        }
     */
      // 不允许在主构造器中 super(name)，没有这种语法
      // def this() { super("tom") }，也不允许在辅助构造器中调用父类构造器
      
      this.age = sAge
      println("Son初始化age = " + age)
  
      println(s"name = $name age = $age")
    }
  ```

#### 7.4.4、覆写字段

- 在Java中，只有方法的重写，没有属性/字段的重写，准确的讲，是隐藏字段代替了重写

  - 在运行过程中，调用对象的成员方法，JVM会将当前调用的方法和对象的实际内存进行绑定 --> 动态绑定
  - Java中的成员属性没有动态绑定技术，在哪里声明，在哪里使用

  ```java
  public class JavaExtendsDemo {
      public static void main(String[] args) {
          //1. 当我们对象调用方法时，会和对象的内存地址进行绑定 --> 动态绑定机制
          //2. 当我们对象调用属性时，没有动态绑定机制，即在哪里调用就返回哪个属性值（就近原则）
          A a = new B();
          System.out.println(a.sum());  //40 -> 30 //如果没有注销B的sum，结果是40，注销后是30
          System.out.println(a.sum1()); //30 -> 20 //如果没有注销B的sum1，结果是30，注销后是20
      }
  }
  
  class A {
      public int i = 10;
      /*
       B注销sum()后，没有sum()，就调用父类A的sum()，而sum()中又调用了getI()，B有就调用B的getI()
       而B的getI()返回的i在B中有声明，所以i=20，所以sum()的结果是30
      */
      public int sum() { return getI() + 10; }
      /*
       同理，B注销sum1()后，就调用父类A的sum1()，sum1()中的i在A中有声明，所以i=10，所以最终结果是20	 */
      public int sum1() { return i + 10; }
      public int getI() { return i; }
  }
  
  class B extends A {
      public int i = 20;
  //    public int sum() { return i + 20; }
      public int getI() { return i; }
  //    public int sum1() { return i + 10; }
  }
  ```

- **覆写字段本质是重写xxx()和xxx_$eq()**，且Scala的方法仍然遵守动态绑定机制，以及Scala对象.属性都是调用对应的方法操作，因此可以通过重写方法来实现覆写字段的效果！

  ```scala
  object TestFiledOverride {
    def main(args: Array[String]): Unit = {
      val obj: A = new B()
      // obj.age 实际是调用的方法 obj.age()
      println("obj.age = " + obj.age) // 20
      
      val obj2: B = new B()
      // obj2.age 实际是调用的方法 obj2.age()
      println("obj2.age = " + obj2.age) // 20
      
      // 强转只是强转引用的类型，并不会改变其本质，最初new的是什么类型，就还是什么类型，
      // 所以obj3调用的age()还是B的age()
      val obj3 = obj.asInstanceOf[A]
      println("obj2.age = " + obj2.age) // 20
    }
  }
  
  class A {
    // 在对应的.class 文件生成 public age()...
    val age : Int = 10
  }
  
  class B extends A {
   
    // 在对应的.class 文件生成 public age()...，这个方法覆盖了父类的 public age()...
    override val age : Int = 20
  }
  ```

- 覆写字段的注意事项和细节：

  - 覆写字段本质是覆写对应的xxx()和xxx_$eq()，所以覆写字段还是使用override关键字

  - val属性只能重写另一个val属性 或 重写不带参数的def

    ```scala
      class A {
        // 如果我们将val age 改成 var age 就会报错
        // 分析原因
        /*
          因为：如果写成了 var age : Int = 10, 那么在对应的 .class 文件就会生成
          public int age() 和 public void age_$eq(xx) 的方法。
      
          但是：子类 B 对应的 .class 文件因为是
          override val age : Int = 20 只会生成 public int age()
      
          这样就会出现对B类的对象进行设置和取值不一致的问题：
          age = 40  调用的是A类的 public void age_$eq(xx)
          println(age) 取值时，调用的是B类的 public int age()
          这时不一致的问题出现了，可能出现你设置的age是40，
          但取出来的age是其他的值（比如age在子类B构造器初始化过）
          因此在scala中子类的val只能去重写父类的val 
         */
        val age: Int = 10
      }
    
      class B extends A {
        override val age: Int = 20
      }
    ```

    ```scala
    class A {  
      def sal(): Int = {
          return 10
      }
    }
    
    class B extends A {
      override val age : Int = 20
      /*
       说明这里的 override val sal : Int = 20 在对应的.class 中会生成
       public int sal() {}.. 方法，因此就重写了A类的sal()方法
       特别注意：如果A类的 sal()方法是有参数的，
       比如：sal(i:Int)那么就不能构成方法重写，属于重载的概念
       */
      override val sal : Int = 20
    }
    
    ```

  - 重写抽象属性

    - 属性没有初始化就是抽象属性

    - ==抽象属性并不会声明，但是会自动生成抽象方法，所以类必须声明为抽象类==

      ```scala
      abstract class A {
        var age: Int = 10 // 普通属性
        var name: String  // 抽象属性
      }
      
      class B extends A {
        override var name: String = _
      }
      
      public abstract class A {
          public abstract String name();
          public abstract void name_$eq(final String p0);
      }
      
      public class B extends A {
          private String name;
          
          @Override
          public String name() { return this.name; }
          
          @Override
          public void name_$eq(final String x$1) { this.name = x$1; }
      }
      ```

    - 如果是覆写一个父类的抽象属性，那么override关键字可省略。原因：父类的抽象属性，生成的是抽象方法，本质是实现方法，因此就不涉及到方法重写的概念，因此override可省略，保留也不报错

#### 7.4.5、抽象类

- 在Scala中，通过abstract关键字标记不能被实例化的类-->抽象类

  - 抽象类可以有普通属性、抽象属性（没有初始化的属性）

  - 抽象类可以有普通方法、抽象方法

    - 抽象方法只要省掉方法体即可，不可以画蛇添足用abstract标记，因为==abstract关键字只能用来修饰类==

      abstract modifier can be used only for classes

    - ==抽象方法最好指定返回类型，没写就默认是Unit==

  ```scala
  abstract class Employee {
    var name:String = _ // 普通属性
    var sal:Double      // 抽象属性
  
    def work = "努力工作..." // 普通方法
    def getAnnual(): Double // 抽象方法
  }
  ```

- 抽象类的价值更多是在于设计，是设计者设计好后，让子类继承并实现抽象类

- Scala抽象类使用的注意事项

  - 如果一个类继承了抽象类，则它必须实现抽象类的所有抽象方法和抽象属性，除非它自己也声明为abstract类
  - 抽象方法和抽象属性不能使用private、final来修饰，因为这些关键字都是和重写/实现相违背的。

- 老程序员把面向对象也叫oo

#### 7.4.6、匿名子类

- 和Java一样，可以通过包含带有定义或重写的代码块的方式创建一个匿名的子类

  ```scala
    def main(args: Array[String]): Unit = {
      val monster = new Monster {
        override var name: String = "牛魔王"
        override def cry(): Unit = {
          println(s"${name}哼哼叫唤..")
        }
      }
      monster.cry()
    }
  
    abstract class Monster {
      var name: String
      def cry()
    }
  ```

## 8、面向对象编程（高级）

### 8.1、伴生类和伴生对象

- 静态属性、静态方法是属于类的，针对的是所有对象，并不是针对单独对象，所以老马认为静态并不是面向对象

- Scala中静态的概念--==伴生对象==
  - Scala语言是完全面向对象的语言，所以并没有静态的操作，即在Scala中没有静态的概念。
  - 但是为了能够和Java语言交互，因为Java中有静态概念，就设计了一种特殊的对象来==模拟**类对象**==，我们称之为类的伴生对象。这个类的所有静态内容都可以放置在它的伴生对象中声明和调用

  ```scala
  /*
    1.在同一个.scala文件中，如果有class Person和object Person，就称class Person为伴生类
    2.在同一个.scala文件中，如果只有class Person，class Person就是一个普通的类
    3.如果有class Person，class Person会在底层生成一个Person.class，
      将Person非静态内容写入到class Person
   */
  class Person {
    var name:String = _
  }
  /*
    1.在同一个.scala文件中，如果有class Person和object Person，就称object Person为伴生对象
      且在底层中，【class Person会生成Person.class】；
      object Person会生成Person$.class，将Person的静态内容写入到object Person
      
    2.在同一个.scala文件中，如果只有object Person，【object Person会生成两个文件】，
      一个Person.class（默认的内容），一个Person$.class（对应Object Person的内容）
      所以有伴生对象必定有伴生类，但是有（普通）类不一定有伴生对象
   */
  object Person {
    var age:Int = _
    def say() = println("say hello")
  }
  ```


#### 8.1.1、伴生对象底层分析

- object Person是如何实现静态的效果呢？【面试】

  - 反编译

    ```scala
    public class Person {
        // ------------------------------class Person自己的内容------------------------------
        private String name;
        
        public String name() { return this.name; }
        
        public void name_$eq(final String x$1) { this.name = x$1; }
        
        // 非静态的有可能去调用静态的内容，所以class Person会使用【Person$.MODULE$】去调用静态内容
        // -----------------------通过Person$.MODULE$来包装object Person的内容---------------
        
        public static void age_$eq(final int x$1) { Person$.MODULE$.age_$eq(x$1); }
        
        public static int age() { return Person$.MODULE$.age(); }
        
        public static void say() { Person$.MODULE$.say(); }
    }
    // =====================================================================================
    public final class Person$ {
        public static final Person$ MODULE$;
        private int age;
        
        static { new Person$(); }
        
        public int age() { return this.age; }
        
        public void age_$eq(final int x$1) { this.age = x$1; }
        
        public void say() { Predef$.MODULE$.println((Object)"say hello"); }
        
        private Person$() { MODULE$ = this; }
    }
    ```

  - 从底层的代码分析，我们看到：

    - 在调用object Person的属性和方法时，==总是通过**Person$.MODULE$**这个静态对象来调用属性和方法==

      ```scala
      object StaticDemo {
        def main(args: Array[String]): Unit = {
          println(Person.age)
          println(Person.say())
        }
      }
      // 如果在其他类调用object Person的属性和方法，反编译后发现也是通过Person$.MODULE$来调用的
      public void main(final String[] args) {
          Predef$.MODULE$.println((Object)BoxesRunTime.boxToInteger(
      		Person$.MODULE$.age())); // Person$.MODULE$.age()
          final Predef$ module$ = Predef$.MODULE$;
          Person$.MODULE$.say();		 // Person$.MODULE$.say()
          module$.println((Object)BoxedUnit.UNIT);
      }
      ```

    - 在整个程序，==始终只有一个Person$.MODULE$==，就意味着MODULE$的属性和方法始终是同一个（即属性和方法只有一份，相当于是共享数据），这样就实现了静态的效果！

#### 8.1.2、伴生对象快速入门案例

- 案例：伴生对象解决小孩游戏问题

  ```scala
  // 有一群小孩在玩堆雪人，不时有新的小孩加入，请问如何知道现在共有多少人在玩
  object ChildGame {
    def main(args: Array[String]): Unit = {
      val child1 = new Child("小明")
      child1.playGame()
      val child2 = new Child("小红")
      child2.playGame()
      // child1.showChild 静态内容只能通过伴生对象调用
      Child.showChild
    }
  }
  
  class Child(cName: String) {
    var name:String = cName
  
    def playGame(): Unit = {
      println(s"${name}玩游戏")
      Child.totalNum += 1
    }
  }
  
  object Child {
    var totalNum: Int = 0
    def showChild = println(s"共有${totalNum}个小孩玩游戏")
  }
  ```

#### 8.1.3、伴生对象小结

- Scala中伴生对象采用object关键字声明，伴生对象中声明的全是"静态"内容，可以通过伴生对象名称直接调用
  - "静态"打引号是因为Scala没有static关键字，只是通过伴生对象实现静态效果而已
- 伴生对象对应的类称之为伴生类，伴生对象的名称应该和伴生类名一致。
- 伴生对象中的属性和方法都只能通过伴生对象名直接调用访问
  - 在Scala中要调静态内容，只能通过伴生对象调用，不像Java对象可以调用静态内容，Scala更清晰，静态内容是属于类，不属于单个对象的，就只能让伴生对象调用静态内容！
  - ==伴生类中 通过 伴生对象 调用静态内容==
  - ==伴生对象中 通过 伴生类的对象 调用非静态内容==
- 从语法角度来讲，所谓的伴生对象其实就是类的静态方法和静态变量的集合
- 从技术角度来讲，==Scala还是没有生成静态的内容，只不过是将伴生对象生成了一个新的类，实现属性和方法的调用==。
- 从底层原理看，伴生对象实现静态特性是依赖于public static final MODULE$ 实现的。 
- 要求==伴生对象的声明应该和伴生类的声明在同一个源码文件==中，如果不在同一个文件中会运行错误！但是如果没有伴生类，也就没有所谓的伴生对象了，所以放在哪里就无所谓了。
- 如果class A独立存在，那么A就是一个普通类， 如果object A独立存在，那么A就是一个"静态"性质的对象，即类对象，在object A中声明的属性和方法可以通过A.属性和A.方法来实现调用

#### 8.1.4、伴生对象-apply方法

- 在伴生对象中定义apply方法，可以实现通过 类名(参数) 方式来创建对象实例

  - 发现 类名(参数) 时，会根据参数的类型去找对应的apply方法（即apply支持重载）

  - 注意：

    - ==声明apply方法时==，就算没有参数，也==不能省略apply后的()==，否则创建对象时编译器不识别

    - 就算apply方法没有参数，==创建对象时，也不能省略类名后的()==，否则返回的是类型：类名.type

      ```scala
        val frock = Frock() // 省略apply后的()，编译器直接报apply does not take parameters
        // val forck = Frock   省略Frock后的()，forck的类型不是Frock，而是Frock.type
        ...
        // def apply: Frock = new Frock() 错误
        def apply(): Frock = new Frock()
      ```

  ```scala
  object ApplyDemo {
    def main(args: Array[String]): Unit = {
      val car1 = Car("宝马", 10.1) // final Car car2 = Car$.MODULE$.apply("宝马", 10.1);
      println(car1)
      val car2 = Car("奔驰")
      println(car2)
    }
  }
  
  class Car(cName: String, cPrice: Double) {
    var name = cName
    var price = cPrice
    // Scala也是可以重写toString的
    override def toString: String = { s"信息如下 : ${this.name} ${this.price}\n" }
    def this(cName: String) { this(cName, 88.8) }
    def this() { this("奥迪", 66.6)}
  }
  
  object Car {
    def apply(cName: String, cPrice: Double): Car = new Car(cName, cPrice)
    def apply(cName: String): Car = new Car(cName)
  }
  ```

#### 8.1.5、单例模式

- 单例模式、代理模式、装饰者模式、观察者模式、工厂模式（简单工厂、工厂方法、抽象工厂）

  > 架构是站在模式更高的层面，模式是处理程序的结构，架构是处理模块的结构
  >
  > 上面的模式，课后有时间去看看

- 为解决线程的安全性（并发）问题，推荐使用饿汉式，更实用，一个对象占用不了多大内存

- 饿汉式，提前就创建好单例对象

  ```scala
  class SingleTon private() {}
  
  object SingleTon {
    private val s: SingleTon = new SingleTon // 直接放在内存，虽然不用确实浪费内存，但是大数据应用层面单例不会特别多，可能也就工厂需要下，所以也不是什么事儿
    def getInstance = s
  }
  ```

- 懒汉式，使用到单例对象时，才去创建

  - 解决线程安全问题最好使用静态内部类，把初始化放在静态内部类，使用时再创建，而且没有线程安全问题

  ```scala
  // 将SingleTon的构造方法私有化
  class SingleTon private() {}
  
  object SingleTon {
    private var s: SingleTon = null
  
    def getInstance = {
      if (s == null) s = new SingleTon
      s
    }
  }
  ```

### 8.2、特质

- 从面向对象来看，接口并不属于面向对象的范畴，因为接口确实不是类，而Scala是纯面向对象的语言，在Scala中，没有接口。Scala语言中，采用trait[特质，特征]来代替接口的概念，也就是说，多个类具有相同的特质（特征）时，就可以将这个特质（特征）独立出来，采用关键字trait声明。
- 在Scala中trait可以理解成是（编译后有）Java==接口+抽象类==
- 传统的oop语言，在A类实现I接口后，那A类的子类B，是可以使用到实现的接口I的方法的。但是从概念上讲，B类并没有实现I接口，只是因为==多态传递==的机制让人在使用的时候，感觉是实现了I接口。
- 而Scala真正做到解耦，通过==动态混入==机制，能够让A使用trait I的方法（实现的或抽象的方法），同时不会对A的子类产生任何影响，==真正做到解耦==。而且动态混入也可以混入多个trait，迅速增强A的功能
- 可以把==特质可以看作是对继承的一种补充==。Scala的继承是单继承，也就是一个类最多只能有一个父类，这种单继承的机制可保证类的纯洁性，比c++中的多继承机制简洁。但对子类功能的扩展有一定影响。所以我们认为: Scala引入trait特征：第一可以替代Java的接口，第二个也是对单继承机制的一种补充

#### 8.2.1、trait的声明和使用

- 声明

  ```scala
  trait 特质名 {
      // 抽象方法
      // 默认实现方法
  }
  ```

  - 如果特质既有抽象方法，又有默认实现方法，则称该特质为富接口

- 使用

  ```scala
  // 没有父类
  class A extends 特质1 with 特质2 with 特质3...
  // 有父类
  class A extends 父类 with 特质1 with 特质2 with 特质3...
  ```

  - trait兼顾接口和抽象类的特点，所以说如果站在抽象类的角度，使用extends也不为过
  - 如果有父类，注意一定要父类写在第一个位置（extends后面），其他特质用with连接

- 在Scala中，==所有的Java接口都可以当做Scala特质使用==

  ```scala
  trait Logger {
    def log(msg: String)
  }
  /* 
   说明
    1. class Console extends Logger with Cloneable with Serializable 
    		中的Serializable是Scala的trait
    2. scala的trait Serializable继承了java.io.Serializable接口
       看源码 trait Serializable extends Any with java.io.Serializable 
    3. 所以我们说所有的java接口都可以当做Scala特质使用，因为是间接继承的
  */
  class Console extends Logger with Cloneable with Serializable {
    def log(msg: String) {
      println(msg)
    }
  }
  ```

#### 8.2.2、类声明时混入特质

- 快速入门案例：

![1547341611565](images/1547341611565.png)

- 要让C类和E类增加获取数据库连接的功能，有三种做法

  - 让A类和D类增加功能，这样显然不好，会污染到B类和F类
  - 直接把功能在写C类和E类，这样虽然不会影响到B类和F类，但是也存在两个问题
    - 规范问题，C类和E类可能是两个不同程序员来写的，他们对方法的名称可能不尽相同，这样规范不容易控制，不利于规范性的开发
    - 假如C类和E类还有子类，同样会污染它们的子类
  - 写一个trait，让C类和E类动态混入该trait就行了，又增加功能，还不会影响到任何类

- 传统方式：类声明时继承trait

  ```scala
  trait MyTrait {
    // 抽象方法
    def getConnect(user: String, pwd: String): Unit
    // 实现方法
    def test(n1: Int) = "hello"
  }
  
  class A {}
  
  class B extends A {}
  
  class C extends A with MyTrait { // 这里先使用传统的方式, 一会再使用动态混入
    override def getConnect(user: String, pwd: String): Unit = {
      println("c连接mysql")
    }
  }
  
  class D {}
  
  class E extends D with MyTrait { // 这里先使用传统的方式, 一会再使用动态混入
    override def getConnect(user: String, pwd: String): Unit = {
      println("e连接oracle")
    }
  }
  
  class F extends D {}
  ```

#### 8.2.3、trait底层分析

- MyTrait反编译后生成接口MyTrait.class和抽象类MyTrait$class.class

```java
// 接口中将特质中的所有方法都声明为抽象的
public interface MyTrait {
    void getConnect(final String p0, final String p1);
    
    String test(final int p0);
}
// 将特质中默认实现方法放入到抽象类
public abstract class MyTrait$class {
    public static String test(final MyTrait $this, final int n1) {
        return "hello";
    }
    
    public static void $init$(final MyTrait $this) { }
}

// C在底层只实现接口MyTrait，当C要调用MyTrait的默认实现方法时，就通过抽象类MyTrait$class调用
public class C extends A implements MyTrait {
    // 看上去c实现了test方法，其实做了一个语法糖，调用MyTrait$class的test()
    @Override
    public String test(final int n1) {
        return MyTrait$class.test(this, n1);
    }
    // 抽象方法，就按照程序员自己写的实现
    @Override
    public void getConnect(final String user, final String pwd) {
        Predef$.MODULE$.println((Object)"c连接mysql");
    }
    
    public C() {
        MyTrait$class.$init$(this);
    }
}
```

- trait可以同时拥有抽象方法和默认实现方法

  - 如果仅有抽象方法，在底层仅会生成一个接口 trait.class
  - 如果又有抽象方法，又有默认实现方法，在底层会生成两个.class
    - 一个接口trait.class，一个抽象类trait$class.class

- **将trait的所有方法都声明为抽象的，放入到接口中**，即使是默认实现方法也声明为抽象的，因为是接口

- **将trait的默认实现方法，放入到抽象类中**

  - 扩展：【MyIdea】属性在底层没有声明，都是声明为对应的抽象方法xxx()和xxx_$eq()
    - 不论是抽象属性还是普通属性，都在接口中声明为抽象方法：abstract xxx()、abstract xxx_$eq()
    - 如果是普通属性，则在抽象类中初始化

- 子类继承trait，在底层仅仅实现接口trait.class，并实现trait所有的方法。

  - 抽象方法：自己实现
  - 默认实现方法：语法糖，通过调用抽象类trait$class.class对应的方法来实现

- 补充说明：

  - 和Java中的接口不太一样的是特质中的方法并不一定是抽象的，也可以有非抽象方法即实现了的方法。
    实现了的方法的术语: 默认实现。（在jdk1.8中接口也可以有默认实现，就是scala的trait的带来的特性）

  - trait也可以继承trait，也可以重写继承的trait方法

    ```scala
    trait Operate {
      def insert( id : Int ): Unit = {
        println("保存数据="+id)
      }
    }
    
    trait DB extends Operate {
      // trait DB insert 重写了  Operate  insert
      // 这时 override 不能去掉
      override  def insert( id : Int ): Unit = {
        println("向数据库中")
        super.insert(id) // 这里的 super.insert调用的是Operate的
      }
    }
    ```

#### 8.2.4、创建对象时动态混入特质

- 除了可以在类声明时继承特质以外，还可以在==构建对象时混入特质==，扩展目标类的功能

- 此种方式也可以应用于对抽象类功能进行扩展（如果有抽象方法，也必须实现）

- 动态混入[mixed in]是Scala特有的方式（Java没有动态混入），可在不修改类声明/定义的情况下，扩展类的功能，非常的灵活，耦合性低（真正做到解耦） 

  > 开发中追求解耦，你的代码一旦出错就是你的问题。不会出现 韩 -> 张三 -> 李四 -> 韩

- 动态混入可以在不影响原有的继承关系的基础上，给指定的类扩展功能

  - 传统的oop语言，在A类实现I接口后，那A类的子类B，是可以使用到实现的接口I的方法的。但是从概念上讲，B类并没有实现I接口，只是因为多态传递的机制让人在使用的时候，感觉是实现了I接口。动态混入就没有这样的问题，耦合性低。

- **动态混入的本质是创建一个匿名子类**

  - 在创建对象时动态混入特质，对该匿名子类对象扩展功能，就不会影响到其他类

  ```scala
  object MixedInDemo {
    def main(args: Array[String]): Unit = {
       // 创建对象时，混入特质
      val oracle = new Oracle with Operate {
        // 实现Operate的抽象方法
        override def update(id: Int): Unit = {}
      }
      /*
        底层是创建一个匿名子类，对该匿名子类对象扩展功能
        Oracle oracle = new Oracle() { 
          public void insert(int id) { Operate.class.insert(this, id); }
          public void update(int id) { }
        };
       */
  
      oracle.insert(1) // ((Operate)oracle).insert(1);
      
      // 动态混入也可以应用于对抽象类功能进行扩展
      val mysql = new Mysql with Operate {
        // 实现自己的抽象方法
        override def select(): Unit = {}
        // 实现Operate的抽象方法
        override def update(id: Int): Unit = {}
      }
      
      /*
          Mysql mysql = new Mysql() { 
            public void insert(int id) { Operate.class.insert(this, id); } 
            public void update(int id) { } 
            public void select() { }
          };
       */
    }
  }
  
  trait Operate {
    def insert(id: Int) = { println(s"插入数据 = $id")}
    def update(id: Int)
  }
  
  class Oracle {}
  
  abstract class Mysql {
    def select()
  }
  ```

- 在Scala中创建对象共有几种方式

  - new、apply、匿名子类、动态混入
- 一句话解释什么时候override可以省略：实现可以省略，重写不可省略

#### 8.2.5、叠加特质

- 构建对象的同时如果混入多个特质，称之为叠加特质

  - 匿名子类**对象构建顺序 为 特质声明顺序**（动态混入顺序），从左到右

    - 不要把trait完全当成Java里面的接口，==trait本质也有抽象类在里面，仍然要延续继承的关系==，即构建时也是进入trait的主构造器，如果有父trait，就进入父trait的构造器完成父trait的构建。

      - 注意：特质也是有构造器的！

    - 因为==构建的是同一个（匿名子类的）对象==，所以如果发现某个父trait已经被构建了，则不会重复构建

      ```scala
      // 构建不同对象
      object TestDemo extends App{
          val b = new B // A...	B...
          val c = new C // A...	C...
      }
      class A { print("A...\t") }
      class B extends A { print("B...\t") }
      class C extends A { print("C...\t") }
      ```

  - 匿名子类对象的**方法执行顺序，会首先从后面的特质的方法开始执行**，即从右到左

    - 因为匿名子类的对象构建顺序为特质声明顺序（动态混入顺序），所以
      **super默认表示的是动态父特质（前一个特质）**
      - 说明：动态混入创建的对象是动态的对象，那么它的继承关系，就不一定是静态的关系，而是一个动态的，即前一个特质（如果有）是后一个特质的动态父特质。
    - Scala在叠加特质的时候，会首先从后面的特质开始执行，特质中如果调用super，并不是表示调用静态父特质（继承关系）的方法，而是向前面（左边）继续查找特质，如果找不到（方法找不到 或者 前一个不是特质，是类），才会去静态父特质查找
    - 总结：方法执行顺序，从右到左；如果有super，先找动态父特质，找不到再找静态父特质
    - 如果想要==指定调用静态父特质的方法==，可以指定：==super[直接父特质]==.xxx(…)
      - 其中的泛型必须是直接父特质，注意是直接，不是间接，不允许跳过继承关系，所以间接父特质会报错

- 案例：

  ```scala
  object HelloScala {
    def main(args: Array[String]): Unit = {
      val mysql1 = new MySQL with DB with File // Operate...Data...DB...File...
      mysql1.insert(888) // 向文件...向数据库...插入数据 = 888
      /* 
      分析过程：
      	先找File的insert() --> 发现File有super.insert(id) --> File的动态父特质是DB --> 
  		DB有insert() --> 发现DB有super.insert(id) --> DB没有动态父特质，找静态父特质 -->
  		Data的inset()
      */
        
      val mysql2 = new MySQL with File with DB // Operate...Data...File...DB...
      mysql2.insert(888) // 向数据库...向文件...插入数据 = 888
    }
  }
  
  trait Operate {
    println("Operate...")
  
    def insert(id: Int)
  }
  
  trait Data extends Operate {
    println("Data...")
  
    override def insert(id: Int): Unit = {
      println("插入数据 = " + id)
    }
  }
  
  trait DB extends Data {
    println("DB...")
  
    override def insert(id: Int): Unit = {
      print("向数据库...")
      super.insert(id)
    }
  }
  
  trait File extends Data {
    println("File...")
  
    override def insert(id: Int): Unit = {
      print("向文件...")
      super.insert(id)
    }
  }
  
  class MySQL {}
  ```

#### 8.2.6、重写抽象方法的特例

- 重新抽象方法的特例：特质在默认实现方法中又调用了super.xxx()（静态父特质的xxx()是抽象方法）

```scala
trait Operate {
  def insert(id : Int)
}
trait File extends Operate {
    override def insert( id : Int ): Unit = {
    println("将数据保存到文件中..")
    super.insert(id) 
  }
}
/* 运行报错，super.insert(id)有问题，因为Operate特质中的insert是抽象方法，这样调用会报：
	method insert in trait Operate is accessed from super. It may not be abstract unless it is overridden by a member declared `abstract' and `override' super.insert(id)
*/
```

- 调用父特质的抽象方法，那么在实际使用时，没有方法的具体实现，无法编译通过，即在实现方法里又调用了抽象方法，就又变成抽象方法了，所以为了避免这种情况的发生，可重写抽象方法，即加入abstract

- ==abstract override==重写抽象方法，==必须考虑动态混入的顺序问题和完整性问题==

  - 理解abstract override：当我们给某个方法增加了abstract override 后，就是明确的告诉编译器，该方法确实是重写了静态父特质的抽象方法，但是重写后，该方法仍然是一个抽象方法（因为没有完全的实现，需要其它特质继续实现 --> **通过动态混入顺序让动态父特质"实现"该重写抽象方法**）
  - 所以重写抽象方法的目的是为了明确super关键字的指向问题，即避免该重新抽象方法的super指向静态父特质

- 案例：

  ```scala
  object HelloScala {
    def main(args: Array[String]): Unit = {
      val mysql = new MySQL with DB with File
      mysql.insert
        
      // 不是说你没调用就不报错，运行过程中，编译器仍然要确定重新抽象方法中的super在哪里，
      // 但是发现super找的还是静态父特质，所以仍然要报错。
      // val mysql2 = new MySQL with File with DB
      // mysql2.insert
        
      // val mysql3 = new MySQL with File File的父特质还是Operate，抽象方法没有实现，报错
      // mysql3.insert
    }
  }
  
  trait Operate {
    def insert()
  }
  trait File extends Operate {
    abstract override def insert(): Unit = {
      println("将数据保存到文件中..")
      // 当重写抽象方法后,这个insert指向哪个特质的insert和混入的顺序有关了.
      // 当var mysql = new MySQL with DB with File 时，
      // 调用 mysql.insert , 这个super.insert()的就指向DB的insert了，即由DB实现了该抽象方法
      super.insert()
    }
  }
  trait DB extends Operate {
    def insert(): Unit = {
      println("将数据保存到数据库中..")
    }
  }
  
  class MySQL {}
  ```

#### 8.2.7、特质中的字段

- 特质中可以定义具体字段（普通属性），如果初始化了就是具体字段，如果不初始化就是抽象字段。

- ==混入该特质的类就具有了该字段，字段不是继承，而是直接加入类==，成为自己的字段。

  ```scala
  object TraitPropertiesDemo {
    def main(args: Array[String]): Unit = {
      val mySQL = new MySQL with DB
      /*
          MySQL mySQL = new MySQL() {
              private String opertype; // 匿名子类中直接加入该字段，不是继承
              public String opertype() { return this.opertype; } 
              public void opertype_$eq(String x$1) { this.opertype = x$1; } 
              public void insert() { DB.class.insert(this); }  
          } ;
      */
    }
  }
  trait Operate {
    var opertype : String
    def insert()
  }
  trait DB extends  Operate {
    var opertype : String = "insert"
    def insert(): Unit = {}
  }
  class MySQL {}
  ```

- 特质中抽象字段在具体的子类中必须被重写。

#### 8.2.8、当有继承类又有叠加特质的构建顺序

- **声明类的同时混入特质**：（父类构造器 --> 混入特质）--> 本类主构造器

  - 实际是构建类对象，在混入特质时，该对象还没有创建，继承和混入的地位是一样的（是一个整体）
  - 声明类的同时混入特质，作为一个整体，所以此方式会影响子类

- **在构建对象时动态混入特质**：（父类构造器 --> 本类主构造器） --> 混入特质

  - 实际是先构造匿名子类对象（对象已经创建了），再一点一点混入特质

- 案例：

  ```scala
  object HelloScala {
    def main(args: Array[String]): Unit = {
      val ff1 = new FF() // E...A...B....C....D....F....
      println()
      val ff2 = new KK() with CC with DD // E...K....A...B....C....D....
    }
  }
  
  trait AA { print("A...") }
  trait BB extends  AA { print("B....") }
  trait CC extends  BB { print("C....") }
  trait DD extends  BB { print("D....") }
  class EE { print("E...") }
  class FF extends EE with CC with DD { print("F....") }
  class KK extends EE { print("K....") }
  ```

#### 8.2.9、扩展类的特质

- ==特质可以继承类==，以用来拓展该特质的一些功能

  - 到这明显地感觉，特质有点像类了（继承类），所以说Scala一切皆为对象

  ```scala
  // LoggedException继承了Exception，所以特质LoggedException就可以使用Exception的方法
  trait LoggedException extends Exception{
    def log(): Unit ={
      println(getMessage()) // 方法来自于Exception类
    }
  }
  ```

- 所有混入该特质的类，会自动成为那个特质所继承的超类的子类

  ```scala
  // 因为UnhappyException继承了（混入）特质LoggedException，而LoggedException又继承了Exception
  // 所以UnhappyException就是Exception的子类
  class UnhappyException extends LoggedException{
      // 证明：已经是Exception的子类了，所以可以重写方法
      override def getMessage = "错误消息！"
  }
  ```

- 如果混入该特质的类已经继承了另一个类(A)，则要求A类是特质超类的子类，否则就会出现多继承现象，发生错误。

  ```scala
  // ok IndexOutOfBoundsException是Exception的子类
  class UnhappyException2 extends IndexOutOfBoundsException with LoggedException
  
  class CCC // CCC extends Exception就正确
  class UnhappyException3 extends CCC with LoggedException // error，因为CCC不是Exception的子类
  ```

#### 8.2.10、自身类型

- 自身类型(self-type)：主要是为了解决特质的循环依赖问题，同时可以确保特质在不扩展某个类的情况下，依然可以做到限制混入该特质的类的类型。

  ```scala
  // Logger就是自身类型特质
  trait Logger{
    // 明确告诉编译器，我就是Exception，如果没有这句话，下面的getMessage不能调用
    this: Exception =>
    def log(): Unit ={
      // 既然我就是Exception, 那么就可以调用其中的方法
      println(getMessage)
    }
  }
  /*
  	下面会报错 llegal inheritance, self-type Console does not conform to Exception
  	分析原因
  		1. Logger 已经是Exception了
  		2. 但是这里Console并没有说明是Excepton的子类，因此出现了
  			self-type Console does not conform to Exception，即自身类型的约束。
  	class Console extends  Logger { }
  
  	如果我们需要混入Logger这种自身类型的特质，需要让该类也继承Excetion
  	这样Console 才能混入Logger，保证都是Excetpion类型
  */
  // 此处必须继承Exception类，否则无法混入logger特质
  class Console extends Exception with Logger {}
  ```

### 8.3、嵌套类

- 在Scala中，你几乎可以在任何语法结构中内嵌任何语法结构。如在类中可以再定义一个类，这样的类是嵌套类，其他语法结构也是一样。嵌套类类似于Java中的内部类。

  - Java中，类共有五大成员：属性、方法、构造器、代码块、内部类
  - 内部类最大的特点就是可以==直接访问私有属性==，并且可以体现类与类之间的包含关系 
  - Scala就把内部类换成嵌套类就可以了

- 嵌套类最多就是在单例模式使用下解决懒汉式的线程安全问题，再使用就是较高级的部分，能看懂语法就行

- Java内部类回顾

  ```java
  public class JavaInnerClassDemo {
      public static void main(String[] args) {
          // 创建一个外部类对象
          OuterClass outer1 = new OuterClass();
          // 创建一个外部类对象
          OuterClass outer2 = new OuterClass();
  
          // 创建Java成员内部类
          // 说明在Java中，将成员内部类当做一个属性，因此使用下面的方式来创建outer1.new InnerClass().
          OuterClass.InnerClass inner1 = outer1.new InnerClass(); // inner1的类型是【InnerClass】
          OuterClass.InnerClass inner2 = outer2.new InnerClass();
  
          // 下面的方法调用说明在java中，内部类只和类型相关，也就是说,只要是
          // OuterClass.InnerClass类型的对象就可以传给形参InnerClass ic
          inner1.test(inner2);
          inner1.test(inner1);
          inner2.test(inner1);
          inner2.test(inner2);
  
          // 创建Java静态内部类
          // 因为在java中静态内部类是和类相关的，使用new OuterClass.StaticInnerClass()
          OuterClass.StaticInnerClass staticInner = new OuterClass.StaticInnerClass();
          System.out.println(staticInner);
      }
  }
  
  class OuterClass { // 外部类
      class InnerClass { // 成员内部类
          // 定义了一个方法,在成员内部类中定义 接收一个InnerClass实例，并输出
          public void test(InnerClass ic) {
              System.out.println(ic);
          }
      }
  
      static class StaticInnerClass {} // 静态内部类
  }
  ```

- Scala嵌套类：

  ```scala
  object ScalaInnerClassDemo {
    def main(args: Array[String]): Unit = {
      // 创建两个ScalaOuterClass实例
      val outer1 : ScalaOuterClass = new ScalaOuterClass();
      val outer2 : ScalaOuterClass = new ScalaOuterClass();
  
      // 创建内部类对象
      // Scala创建内部类的方式和Java不一样，将new关键字放置在前，使用【对象.内部类】的方式创建
      // 注意，从这种创建方式我们可以看出：【Scala的内部类对象和外部类对象是关联的】
      // 因为这个原因：scala有一个新的知识点->类型投影
      val inner1 = new outer1.ScalaInnerClass() // inner1的类型是outer1.ScalaInnerClass 
      val inner2 = new outer2.ScalaInnerClass() // inner2的类型是outer2.ScalaInnerClass
      println(inner1)
      println(inner2)
  
      // 创建静态内部类对象, 这个和java一样
      val staticInner = new ScalaOuterClass.ScalaStaticInnerClass()
      println(staticInner)
    }
  }
  
  class ScalaOuterClass { // 伴生类 => 外部类
  	class ScalaInnerClass {} // 内部类
  }
  object ScalaOuterClass { // 伴生对象
  	class ScalaStaticInnerClass {} // 静态内部类
  }
  ```

  - ==Java中的内部类从属于外部类==，外部类将成员内部类当做一个属性
    - OuterClass.InnerClass inner1 = outer1.new InnerClass();
    - inner1的类型是InnerClass
  - ==Scala中内部类从属于外部类的对象==，所以外部类的对象不一样，创建出来的内部类也不一样
    - val inner1 = new outer1.ScalaInnerClass()
    - inner1的类型是outer1.ScalaInnerClass

#### 8.3.1、嵌套类的使用

- 需求：在内部类访问外部类的私有属性或者私有方法
- 方式一：通过外部类对象访问
  - 访问方式：==外部类名.this==.属性名/方法
  - 外部类名.this 可以理解为外部类的一个实例，Java可以理解为外部类.class
- 方式二：通过外部类别名访问（推荐，简化代码）
  - 访问方式：==外部类名别名==.属性名/方法
  - 外部类名别名等价于外部类名.this

```scala
object ScalaInnerClassDemo extends App {
    val outer1 = new ScalaOuterClass()
    val inner1 = new outer1.ScalaInnerClass()
    inner1.info()
}
class ScalaOuterClass {
  var name: String = "scott"
  private var sal: Double = 1.2
  private  def cry(): Unit = {
    println("cry ....")
  }
  class ScalaInnerClass { 
    def info() = {
      // 访问方式：外部类名.this.属性名
      // 理解:外部类名.this 就是一个外部类实例，java可以这样理解ScalaOuterClass.class
      println("name = " + ScalaOuterClass.this.name
        + " age =" + ScalaOuterClass.this.sal)
      ScalaOuterClass.this.cry()
    }
  }
}
class ScalaOuterClass {
  // 这里的myOuter就是ScalaOuterClass一个别名，等价于ScalaOuterClass.this
  // 注意：如果使用别名，需要将该外部类的属性和方法，放在别名后声明，否则编译报错
  myOuter =>
  class ScalaInnerClass { 
    def info() = { 
      // 访问方式：myOuter.属性名
      println("name = " + myOuter.name
        + " age =" + myOuter.sal)
      myOuter.cry()
    }
  }
  var name: String = "scott"
  private var sal: Double = 1.2
  private  def cry(): Unit = {
    println("cry ....:):)")
  }
}
```

#### 8.3.2、类型投影

- 类型投影是指：在方法声明上，如果使用==外部类#内部类==的方式，表示忽略内部类的对象关系，等同于Java中内部类的语法操作，我们将这种方式称之为类型投影，即：忽略对象的创建方式，只考虑类型

  ```scala
  object ScalaInnerClassTypeInjectionDemo extends App {
      val outer1: ScalaOuterClass = new ScalaOuterClass()
      val inner1 = new outer1.ScalaInnerClass()
      val outer2: ScalaOuterClass = new ScalaOuterClass()
      val inner2 = new outer2.ScalaInnerClass()
      inner1.test(inner1) // ok
      /*
      错误分析：
   	1.Java中的内部类从属于外部类，因此在java中inner.test(inner2)就可以，因为是按类型来匹配的。
   	2.Scala中内部类从属于外部类的对象，所以外部类的对象不一样，创建出来的内部类也不一样，无法互换使用
   	3. 比如你使用ideal 看一下在inner1.test()的形参上，它提示的类型是 outer1.ScalaOuterClass, 而不是ScalaOuterClass
       */
      inner1.test(inner2)
  }
  class ScalaOuterClass {
    class ScalaInnerClass {
      /*
          这里的ScalaOuterClass#ScalaInnerClass就是类型投影
          它的作用是忽略对象的创建方式，只考虑类型
       */
      def test(ic: ScalaOuterClass#ScalaInnerClass): Unit = {
        System.out.println(ic)
      }
    }
  }
  ```

## 9、隐式转换和隐式参数

- 隐式转换是Scala特有语法
- 高精度->低精度 将来转换很多，每个都toXxx很麻烦，引出隐式转换的需求
- 如果在Idea看到下划实线，表示使用了隐式转换

### 9.1、隐式转换函数

- 隐式转换函数是以==implicit==关键字声明的带有==单个参数==的函数。这种函数将会==自动应用==，将值从一种类型转换为另一种类型（支持任意类型的转换，由程序员自己来决定从什么类型转换为什么类型）
- 自动应用的说明 或 隐式转换的原理：
  - ==编译不通过时，Scala编译器会尝试在隐式函数列表中查询可以进行转换的函数==
  - 注意：是在编译阶段转换，不是在运行阶段
- ==隐式转换函数==与函数名称无关，==只与函数签名（函数参数类型和返回值类型）有关==
  - 编译器不是根据隐式函数名来匹配，是根据参数类型和返回值类型来匹配
- 隐式函数可以有多个，即隐式函数列表，但是==需要保证在当前环境下（作用域），只有一个隐式函数能被匹配==
  - 否则在转换时，编译器识别出有两个方法可以使用，但不确定调用哪一个，所以编译器出错

```scala
  def main(args: Array[String]): Unit = {
    implicit def double2Int(d: Double) = d.toInt
    // implicit def double2Int2(d: Double) = d.toInt 保证唯一

    val num1: Int = 8.8 // 反编译：编译器自动将6.6转换成double2Int$1(6.6)
    val num2: Int = 6.6
  }
```

### 9.2、隐式转换函数丰富类库功能

- 如果需要为一个类增加一个方法，可以通过隐式转换来实现。动态增加功能，比如想为MySQL类增加一个delete方法
- 在当前程序中，如果想要给MySQL类增加功能是非常简单的，但是在实际项目中，如果想要增加新的功能就会需要改变源代码，这是很难接受的。而且违背了软件开发的OCP开发原则 [open close principle :  open: 打开，对功能的扩展开放，close : 关闭，对代码修改关闭] 在这种情况下，可以==通过隐式转换函数给类动态添加功能==。
- 原理：编译时发现你这个类没有这个方法，编译器就会去找隐式转换函数，看能否把你这个类转换为拥有这个方法的类，这样就可以给类动态添加功能，又不影响其本身

```scala
  def main(args: Array[String]): Unit = {
    // 将MySQL转成DB。
    implicit def addDelete(mysql: MySQL): DB = {
      new DB
      // 这里也可以传递参数，做一些较为复杂的业务操作，比如MySQL可以传递一个用户名、密码等信息给DB等
    }

    // MySQL ==> DB， 同时还保留MySQL类本身的功能
    val mysql = new MySQL
    mysql.delete() // 反编译：addDelete$1(mySQL).delete()
    mysql.insert()
  }

  class MySQL {
    def insert(): Unit = println("插入数据")
  }

  class DB {
    def delete(): Unit = println("删除数据")
  }
```

### 9.3、隐式值

- 隐式值也叫隐式变量，将某个形参变量标记为implicit，所以编译器会在方法省略隐式参数的情况下去搜索作用域内的隐式值作为缺省参数
- 总结：==查找隐式，没有就近原则，所以不能匹配多个==
- 优先级：实参 > 隐式值 > 默认值，三者都无就报错

### 9.4、隐式类

- 在scala2.10后提供了隐式类，可以使用implicit声明类，隐式类的非常强大，同样可以扩展类的功能，比前面使用隐式转换丰富类库功能更加的方便，在集合中隐式类会发挥重要的作用。
- 其所带的构造参数有且只能有一个
- 隐式类必须被定义在 类 或 伴生对象 或 包对象 里，即隐式类不能是顶级类top-level objects。
  - 顶级类的意思是可以独立存在，也就是说隐式类必须是在别的类里，不能独立
  - 隐式类的名称取决于包它的类，包它的类$隐式类$2
- 隐式类不能是case class（case class在后续介绍 样例类）
- 作用域内不能有与之相同名称的标识符

### 9.5、隐式转换的时机

- 当方法中的参数的类型与目标类型不一致时
- 当对象调用所在类中不存在的方法或成员时，编译器会自动将对象进行隐式转换（根据类型）
- 【MyIdea】接收错误，返回正确

### 9.6、隐式解析机制

- 即编译器是如何查找到缺失信息的，解析具有以下两种规则：
  - 首先会在当前代码作用域下查找隐式实体（隐式方法、隐式类、隐式对象）。(一般是这种情况)
  - 如果第一条规则查找隐式实体失败，会继续在隐式参数的类型的作用域里查找。类型的作用域是指与该类型相关联的全部伴生模块，一个隐式实体的类型T它的查找范围如下(第二种情况范围广且复杂在使用时，应当尽量避免出现)：
    - 如果T被定义为T with A with B with C,那么A,B,C都是T的部分，在T的隐式解析过程中，它们的伴生对象都会被搜索（知道这个就行了）
    - 如果T是参数化类型，那么类型参数和与类型参数相关联的部分都算作T的部分，比如List[String]的隐式搜索会搜索List的伴生对象和String的伴生对象
    - 如果T是一个单例类型p.T，即T是属于某个p对象内，那么这个p对象也会被搜索
    - 如果T是个类型注入S#T，那么S和T都会被搜索

### 9.7、隐式转换的前提

- 在进行隐式转换时，需要遵守两个基本的前提
  - 不能存在二义性
  - 隐式操作不能嵌套使用（否则会递归，死龟）

## 10、集合（CRUD）

- 集合这里不讲底层
- 不可变集合可以安全的并发访问
- Scala同时支持不可变集合和可变集合，两个主要的包：
  - 不可变集合：scala.collection.immutable
  - 可变集合：scala.collection.mutable
- Scala默认采用不可变集合，对于几乎所有的集合类，Scala都同时提供了可变[mutable]和不可变[immutable]的版本，List就没有可变版本
- Scala的集合有三大类：序列Seq、集Set、映射Map，所有的集合都扩展自Iterable特质，在Scala中集合有可变mutable和不可变immutable两种类型。 
  - 不可变集合：Scala不可变集合，就是这个集合本身不能动态变化。（类似java的数组，是不可以动态增长的）
  - 可变集合：可变集合，就是这个集合本身可以动态变化的。（比如:ArrayList , 是可以动态增长的）
    - Java底层的集合每增加一个元素，地址都是改变的！

### 10.1、不可变集合继承层次一览图

```mermaid
graph TD
a(Traversable)-->b(Iterable)
b-->c1(Set)
b-->c2(Seq)
b-->c3(Map)
c1-->c11(HashSet)
c1-->c12(SortedSet)
c12-->c121(TreeSet)
c1-->c13(BitSet)
c1-->c14(ListSet)
c2-->c21(IndexedSqp)
c21-->c211(Vector)
c21-->c212(NumericRange)
c21-->c213(Array)
c21-->c214(String)
c21-->c215(Range)
c2-->c22(LinearSeq)
c22-->c221(List)
c22-->c222(Stream)
c22-->c223(Queue)
c22-->c224(Stack)
c3-->c31(HashMap)
c3-->c32(SortedMap)
c32-->c321(TreeMap)
c3-->c33(ListMap)
```

- Set、Map是Java中也有的集合
- Seq是Java没有的，我们发现List归属到Seq了，因此这里的List就和java不是同一个概念了
- 我们前面的for循环有一个1 to 3，就是IndexedSeq下的Range
- String也是属于IndexeSeq
- 我们发现经典的数据结构比如Queue和Stack被归属到LinearSeq
- 大家注意Scala中的Map体系有一个SortedMap，说明Scala的Map可以支持排序，而Java的map默认不支持排序的
- IndexSeq和LinearSeq的区别
  - IndexSeq是通过索引来查找和定位，因此速度快，比如String就是一个索引集合，通过索引即可定位 
  - LineaSeq是线型的，即有头尾的概念，这种数据结构一般是通过遍历来查找，它的价值在于应用到一些具体的应用场景（电商网站，大数据推荐系统：最近浏览的10个商品）

### 10.2、可变集合继承层次一览图

![1547187682698](images/1547187682698.png)

### 10.3、数组

#### 10.3.1、定长数组

- 定义定长数组：

  ```scala
  // 方式一：val arr = new Array[T](length)
  val arr1 = new Array[Int](3)
  arr1(0) = 1 // 赋值
  for (i <- arr1) println(i)
  // 方式二：val arr = Array(xx, yy, zz, ...)
  val arr2 = Array(1, 3, "xxx")
  ```

#### 10.3.2、变长数组

- 定义变长数组：

  ```
  
  ```

- ArrayBuffer是变长数组，类似java的ArrayList
- val arr2 = ArrayBuffer[Int]() 也是使用的apply方法构建对象
- def append(elems: A*) { appendAll(elems) } 接收的是可变参数
- 每append一次，arr在底层会重新分配空间，进行扩容，arr2的内存地址会发生变化，也就成为新的ArrayBuffer

#### 10.3.3、多维数组

#### 10.3.4、数组-Scala数组与Java的List的互转

### 10.4、元祖

- 元组也是可以理解为一个容器，可以存放各种相同或不同类型的数据。说的简单点，就是将多个无关的数据封装为一个整体，称为元组，最大的特点灵活，对数据没有过多的约束。 //需求-> 高效率 
- 注意：元组中最大只能有22个元素
- 

### 10.5、List

- 因为在package object scala中定义了List，所以可以直接使用List、Nil，不用导包
- 静态导入？ 放在包对象中的内容不用指定类名，可以直接使用
- 虽然val num = 1 不能 num += 1，但是可以val num2 = num + 1
  - List追加 冒号最近的是List

### 10.6、ListBuffer

### 10.7、队列Queue

- ++= 打散集合，把集合的每个元素加进去

### 10.8、映射Map

### 10.9、集Set

- 用的较少



## 11、集合（应用）

- 不管什么集合，都有map映射操作
- 






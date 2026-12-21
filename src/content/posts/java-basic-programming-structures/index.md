---
title: "Java的基本程序设计结构"
published: 2023-11-04
updated: 2023-11-16
description: "从最简单的java应用程序开始，展开对java基础语法的介绍。"
image: "./cover.png"
tags: ["Java", "Java核心技术卷I"]
category: "Java"
draft: false
---

## 最简单的Java应用程序

```java
public class FirstSample {
  public static void main(String[] args) {
    System.out.println("Hello world!");
  }
}
```

执行该代码块会在屏幕上打印：Hello world!

### Java的规范

- 类名：大驼峰命名法（帕斯卡命名法），每个单词首字母大写,可与数字结合使用
- 源代码的文件名：与公共类名字相同，以.java为扩展名。
- main方法：类型为public

## 注释

1. 单行注释：//代码
2. 多行注释：/\*代码块\*/
3. 文档注释：

    ```java
    /**
     *代码行1
     *代码行2
     *代码行3
     */
    ```

## 数据类型

java是一种强类型语言，必须为每个变量声明一种数据类型。

### 4种整型

整型相当于整数，指没有小数部分的数值，可以为负数。不同整型的区别在于申请用来存储数据的空间大小不同。

| 类型 | 存储大小 | 取值范围 |
| --- | --- | --- |
| byte | 1字节=8bit(位) | \-128~127 |
| short | 2字节 | \-32768~32767 |
| int | 4字节 | 约在正负21亿之间 |
| long | 8字节 | 很大 |

当你不想用十进制表达数值时，用十进制的数字加上前后缀即可表示不同进制。

| 进制 | 表示方法 | 32的表示 |
| --- | --- | --- |
| 二进制 | 前缀0b或0B | 0b100\_000 |
| 八进制 | 前缀0 | 040 |
| 十六进制 | 前缀p | p20 |

### 2种浮点型

表示有小数部分的数值。根据精度（小数位数）分为两种类型。

| 类型 | 存储大小 | 取值范围 |
| --- | --- | --- |
| float | 4字节 | 大约有效位数6~7位 |
| double | 8字节 | 大约有效位数6~7位 |

### 字符类型

字符类型char原本用来表示单个字符，现在有一些Unicode字符需要两个char值来表示。char类型的字面值需要用单引号括起来。char类型的值可以用十六进制表示，需要用\\u作为前缀转义。

下面是特殊字符的转义序列

| 转义序列 | 名称 | Unicode值 |
| --- | --- | --- |
| \\b | 退格 | \\u0008 |
| \\t | 制表 | \\u0009 |
| \\n | 换行 | \\u000a |
| \\r | 回车 | \\u000d |
| \\“ | 双引号 | \\u0022 |
| \\‘ | 单引号 | \\u0027 |
| \\\\ | 反斜杠 | \\u005c |

### 布尔类型

boolean类型有两个值：false和true，用来判定逻辑条件。整型和boolean之间不能相互转换。

## 变量与常量

### 变量类型

每个变量都有一个数据类型。声明时，类型位于变量名之前。

```java
int number
double number2
int[] numbers
```

### 变量初始化

初始化时用等号赋值，也可以在声明时就初始化。

```java
number = 1;
int number3 = 2;
```

### 常量关键字

Java用关键字final指示常量，表示只能被赋值一次。习惯上常量名全大写。

### 类常量

使用static 在main方法外修饰常量，则该类的任何方法都可以使用这个常量。

使用public 修饰类常量，则其他类的方法也可以使用这个常量。

### 枚举类型

有时候，变量的取值只在一个有限的集合内。在变量中很可能保存的是一个错误的值。针对这种情况， 可以自定义枚举类型。枚举类型包括有限个命名的值。 如：

```java
enum Size{ SMALL, MEDIUM, LARGE, EXTRA.LARCE };
```

现在可以声明这种类型的变量：

```java
Size s = Size.MEDIUM;
```

Size 类型的变量只能存储这个类型声明中给定的某个枚举值，或者 null 值，null 表示这个变量没有设置任何值。

## 运算符

### 算术运算符

| 符号 | 名称 | 用法 |
| --- | --- | --- |
| + | 加 |  |
| \- | 减 |  |
| \* | 乘 |  |
| // | 除 | 当两个操作数都是整数时表示整数除法，否则表示浮点除法 |
| % | 取模（求余） |  |

### 结合赋值和运算符

可以在赋值中使用二元运算符，这是一种很方便的简写形式。

x += 4 等价于 x = x + 4。

注意这是右结合，也就是说，右边的会先算，如

a += b += c 等价于 a = a + (b + c)

### 自增自减运算符

n++ 等价于 n += 1

n– 等价于 n -= 1

### 关系运算符

\== 检测数值是否相等，相等返回true

!= 检查数值是否不相等,不相等返回true

\>、<、>=、<=同理

### 逻辑运算符

逻辑运算符是短路设计，只要第一个关系运算可以确定表达式的值，就不判断第二个关系运算的结果。

&&、||、！

### 三元运算符

condition ? expression1 : expression2

条件为真则返回expression1的值，否则返回expression2的值。

x < y ? y - x : x - y; //返回x与y的差的绝对值。

### 位运算符

了解位运算需要先了解机器码与真值、原码反码与补码

#### 机器码与真值

#### 原码、反码、补码

#### 位运算

处理整型类型时，可以直接对组成整型数值的各个位完成操作。位运算符包括：

& (“and”)

| (“or”)

^ (“XOr”)

~ (“not”)

### 移位运算符

- \>>
- <<
- \>>>
- <<<

### 数字函数与常量

通常调用数字函数和常量需要前缀”Math.”，但是只要在源文件静态导入就不用了。代码如下

import static java.lang.Math.\*;

| 函数名 | 含义 | 备注 |
| --- | --- | --- |
| pow(a,b) | 幂函数 | pow(2,3)表示2的3次方 |
| sqrt(x) | 算术平方根函数 | sqrt(4)表示4的算术平方根 |
| floorMod(被除数,除数) | 取余函数 | 对于负数也可以得到负余数 |
|  | 三角函数 |  |
| sin(x) | 含义 | 备注 |
| cos(x) | 含义 | 备注 |
| tan(x) | 含义 | 备注 |
| atan(x) | 含义 | 备注 |
|  | 对数函数 |  |
| log(x) | 以自然对数为底 |  |
| log10(x) | 以10为底 |  |
| exp(x) | 指数函数 |  |

两个表示派和e常量的近似值：

PI、E

### 数值类型之间的转换

经常需要将一种数值类型转换为另一种数值类型。下面介绍合法的转换及其精度损失情况。

占据空间小的数值类型转化为大的不损失精度：

byte->short->int->long

char->int

int->double

float->double

否则损失精度：

int->float

long->float

long->double

二元计算经常会发生数值类型转换

- 如果两个操作数中有一个是 double 类型， 另一个操作数就会转换为 double 类型。
- 否则，如果其中一个操作数是 float 类型，另一个操作数将会转换为 float 类型。
- 否则， 如果其中一个操作数是 long 类型， 另一个操作数将会转换为 long 类型。
- 否则， 两个操作数都将被转换为 int 类型。

### 强制类型转换

在计算时接受精度损失可以进行cast(强制类型转换)，用法如下：

```java
double x = 9.997;
int nx = (int)x;
```

这样子nx的值就是整数部分的9。如果想四舍五入则先用Math.round()方法，由于该方法的返回值类型是long，long转为int是不合法的，因此仍然需要强制类型转换。

```java
int nx = (int)Math.round(x);
```

## 大数

如果基本的整数和浮点数精度不能够满足需求， 那么可以使用java.math 包中的两个类：Biglnteger 和 BigDecimaL 这两个类可以处理包含任意长度数字序列的数值。

### BigInteger、BigDecimal的作用

Biglnteger 类实现了任意精度的整数运算， BigDecimal 实现了任意精度的浮点数运算。

### BigInteger、BigDecimal的用法

使用静态的 valueOf方法可以将普通的数值转换为大数值。

```java
BigInteger a = BigInteger.valueOf(100);
```

处理大数值需要使用大数值类中的 add 和 multiply 方法。

```java
BigInteger c = a.add(b);//c = a + b
BigInteger d = c.multiply(b.add(BigInteger.valueOf(2)));//d = c * (b + 2)
```

## 数组

数组是一种数据结构， 用来存储同一类型值的集合。通过一个整型下标可以访问数组中的每一个值。

### 数组声明

```java
int[] a = new int[number];//不要求number是常量
```

### 数组初始化

- 默认初始化：数字数组所有元素初始化为0，boolean数值初始化为false，对象数组初始化为null。
- 人为初始化：可在声明时初始化，如：`int[] smallPrimes = {2, 3, 5, 7}`
- 初始化匿名数组：`new int[] {17, 19, 23, 29}`

### 数组拷贝

- 引用拷贝：使用等号，两个变量引用同一个数组
- 值拷贝：Arrays.copyOf(原数组，新数组的长度)

### 命令行参数

```java
public static void main(String[] args) {}
```

运行类等价于运行main方法，因此在命令行运行时可以给args赋值，如

java 类名 参数一的值 参数二的 参数三

### 数组排序

对数值型数组进行排序， 可以使用 Arrays 类中的 sort 方法：

```java
int[] a = new int[10000];
Arrays.sort(a)
```

### 多维数组

多维数组将使用多个下标访问数组元素， 它适用于表示表格或更加复杂的排列形式。其本质是一维数组的元素是一维数组。

声明

`double[][] balances;`

初始化

`balances = new double[][];`

遍历

```java
for (double[] row: balances) {
  //print table row
  for (double b: row)
  // %10.2指将浮点数从左往右占10个位，其中小数点后占两位，不够则后面用空格占位
  // 打印数组要用printf方法，而不是println
    System.out.printf("%10.2f",b);
  }
```

## 字符串

事实上，Java字符串就是Unicode字符序列。Java没有内置的字符串类型，而是在标准Java类库中提供了一个预定义类String。每个用双引号括起来的字符串都是该类的一个实例。

### 长度——码点与代码单元

Java 字符串由 char 值序列组成,length()将返回采用 UTF-16 编码表示的给定字符串所需要的代码单元数量。

```java
String greeting = "Hello";
int n = greeting.length(); //is 5
```

要想得到实际长度(字符个数)，即码点数量：

```java
int cpCount = greeting.codePointCount(0, greeting.length());
```

一般（不含辅助字符时）代码单元数量与码点数量相同。

### 空串与Null串

空串是一个字符串对象，长度为0，内容为空，而null是一个特殊的值，表示没有对象与该变量关联。检查一个字符串是否为空可以用：

`if(str.length() == 0)`

或

`if(str.equals(""))`

想判断一个字符串变量不为空也不为null：

`if(str != null && str.length() != 0)`

### 截取

String类的substring方法可以从一个较大的字符串中提取出一个子串

```java
String greeting = "Hello";
String s = greeting.substring(0,3);
```

创建了一个由字符串”Hel”组成的字符串。显然，从0开始计数，直到3前面为止，是左开右闭区间。

### 拼接

#### +号拼接字符串

Java允许用’+’拼接两个字符串。

```java
String expletive = "Expletive";
String PG13 = "deleted";
String message = expletive + PG13;
```

message的值为:Expletivedeleted。这种拼接通常发生在输出语句，如：

`System.out.println("This answer is " + answer);`

#### join方法拼接字符串

如果需要把多个字符串放在一起， 用一个定界符分隔，可以使用静态 join 方法：

`String all = String.join(" / ", "S", "M", "L", "XL");`

all的值为：S / M / L / XL

### 检测字符串是否相等

检测字符串是否每个字符都相等采用equals()方法，返回true或false。该方法的比较对象可以是字符串变量，也可以是字符串常量。如：

```java
a.euqals(b);
"Hello".equals(greeting);
```

检测字符串相等时想忽略大小写可用equalsIgnoreCase()方法。

强烈建议不用==检测两个字符串是否相等！该运算符只能确定两个字符串是否是同一个字符串对象/字符串常量。

```java
String greeting = "Hello";
if(gretting.substring(0,3) == "Hel")
//probably false
```

### 修改字符串

String 类没有提供用于修改字符串的方法。如果想修改字符串，需要提取要的字符串，再拼接上替换的字符串：

```java
String greeting = "Hello";
//想把Hello变成Help!
greeting = greeting.substring(0,3) + "p!";
```

由于String不能修改，因此在Java文档里将String类对象称为不可变字符串，字符串“ Hello” 永远包含字符 H、 e、1、 1 和 o 的代码单元序列， 而不能修改其中的任何一个字符。当然，可以修改字符串变量，让它引用另一个字符串。

### 可变字符串

有时需要由较短的字符串构建字符串，如按键或来自文件中的单词，但每次连接字符串都会重新构建一个新的String对象，既耗时又浪费空间，使用可变字符串StringBuilder类可避免这个问题。

```java
StringBuilder builder = new StringBuilder();
builder.append(ch); //为builder变量添加字符串ch
builder.append(str); //在ch后面添加str
String completedString = builder.toString(); //利用StringBuilder对象得到同字符序列的String对象
```

## 输入输出

用于输入输出的类是Scanner类，源代码在java.util包中，需要在文件开头使用关键字import加载包。

`import java.util.*;`

### 键盘输入

```java
//首先构造Scanner对象，并与“标准输入流”System.in关联：
Scanner in = new Scanner(System.in);
//接着调用实例Scanner类的方法实现输入：
System.out.print("What is your name?");
int age = in.nextInt(); //从键盘读取一个整数
String firstName = in.next(); //读取一个单词（以空白作为分隔符）
String name = in.nextline(); //读取一行
```

### 控制台格式化输出

Java SE 5.0沿用了C语言库函数中的printf方法：

`System.out.printf("%8.2f", x);`

用8个字符的宽度和小数点后两位字符的精度打印x。也就是说，打印输出一个空格和7个字符:

`(一个空格)3333.33`

在printf中，可以使用多个参数，例如：

`System.out.printf("Hello,%s. Next year, you'll be %d", name,age);`

每一个以%字符开始的格式说明符都用相应的参数替换。格式说明符尾部的转换符将告诉计算机被格式化的数值类型：f 表示浮点数，s 表示字符串，d 表示十进制整数。

### 控制格式化输出的标志

标志可以控制格式化输出。如，逗号标志增加了分隔符：

`System.out.printf("%,.2f", 1000 / 3.0);`

打印

`3,333.33`

可以使用多个标志，如，”%,(.3f” 使用分组的分隔符并将负数扩在括号内。

| 标志 | 作用 | 举例 |
| --- | --- | --- |
| + | 打印正数和负数的符号 | +3333.33 |
| 空格 | 在正数之前添加空格 | 3333.33 |
| 0 | 数字前面补0 | 003333.33 |
| - | 左对齐 | \|3333.33 \| |
| ( | 将负数括在括号内 | (3333.33) |
| , | 添加分组分隔符 | 3,333.33 |
| #（对于f格式） | 包含小数点 | 3,333. |
| #(对于x或0格式) | 添加前缀0x或0 | 0xcafe |
| \$ | 给定被格式化的参数索引。例如,%l\$d, ％l\$x将以十进制和 |  |
| 十六进制格式打印第1个参数 | 159 9F |  |
| < | 格式化前面说明的数值。 例如，％d%<X 以十进制和十六进制 |  |
| 打印同一个数值 | 159 9F |  |

### 文件输入与输出

#### 读取文件——文件输入

构建该文件的Scanner对象，如果文件名包含反斜杠，则需要再加一个反斜杠转义。

`Scanner in = new Scanner(Paths.get("myfile.txt","UTF-8"));`

#### 写入文件——文件输出

构造PrintWriter对象。如果文件不存在则创建该文件。

`PrintWriter out = new PrintWriter("mynewfile.txt","UTF-8");`

## 控制流程

### 块作用域

块，即复合语句。是指由一对大括号括起来的若干条简单的Java语句。块确定了变量的作用域。一个块可以嵌套在另一个块中，不能在嵌套的两个块中声明同名的变量。

### 分支语句——条件语句

#### if语句

```java
if(condition) {
  statement1；
  statement2；
  ...
} else if(condition2) {
  statement3;
  statement4;
  ...
} else {
  statement5;
}
```

#### switch语句

```java
switch (choice) {
  case 1: {
    statement1；
    statement2；
    ...
    break;
  }
  case 2: {
    statement1；
    statement2；
    ...
    break;
  }
  ...
  default: {
    statement1；
    statement2；
    ...
    break;
  }
}
```

case标签可以是：

- 类型为 char、byte、 short 或 int 的常量表达式。
- 枚举常量。
- 字符串字面量（如：”yes”）。

    若是没有break语句，switch将从与选项值相匹配的case标签处开始执行直到遇到break语句或者switch语句执行结束。

### 循环语句

循环意味着反复重复一段代码，直到满足跳出循环的条件。当使用break时，可以跳出一层循环，当使用continue时可以跳过该层循环的该次循环剩下的代码。

#### while 循环

```java
while(condition) {
  statement1;
  statement2；
  ...
}
```

#### dowhile 循环

```java
do {
  statement1;
  statement2；
  ...
}while(condition);
```

#### for 循环

```java
for (int i = 0; i < number; i++) {
  statement1;
  tatement2；
  ...
}
```

#### foreach循环

```java
for each element in a,对a数组的每一个元素都进行一次该循环。
  for (emementType element: a) {
    statement1;
  }
```

---
title: "Java程序设计环境"
published: 2023-11-03
updated: 2023-11-16
description: "程序员开发java程序需要下载的工具介绍。"
image: "./cover.png"
tags: ["Java", "Java核心技术卷I"]
category: "Java"
draft: false
---

# Java开发工具包

## 下载JDK

相关术语

| 术语名 | 缩写 | 解释 |
| --- | --- | --- |
| Java Development Kit | JDK | 编写Java程序的程序员使用的软件 |
| Java Runtime Environment | JRE | 运行Java程序的用户使用的软件 |
| Software Development Kit | SDK | 过时的术语，指1998~2006年间的JDK |
| Java2 | J2 | SDK别称 |
| Java Standard Edition | JavaSE | 用于桌面或简单服务器应用的标准版Java平台 |
| Java Enterprise Edition | JavaEE | 用于复杂服务器应用的企业版Java平台 |
| Java FX |  | 用于图形化用户界面实现的工具包 |

> 为了反映jdk1.2的重大改进，Java平台更名为Java2，包括的版本号为：1.2~1.5。
>
> 2006年版本号得到简化，取消了Java2的平台称谓，平台称谓与jdk版本统一：Java SE 6即为jdk1.6。
>
> 目前常用、较稳定的是**Java SE 8**，即**jdk1.8**，故下载该版本即可。

## 安装JDK

JDK路径后续需要用到，最好不要包含中文以及空格。

## 解压库源文件

java的源文件代码较多，jdk将其压缩为src.zip文件保存在jdk/src.zip中，我们需要将其解压在jdk/src方便使用

## Java程序的运行流程

1. 编写源文件

    安装java语法规范编写的程序即为源文件
2. 生成字节码

    存放在bin目录下的编译器（javac.exe）用源文件生成字节码文件（类名.class）
3. 执行

    存放在bin目录下的运行器（java.exe）启动Java虚拟机(JVM)进程运行字节码文件，这个时候除了源文件生成的字节码文件，往往需要JDK自带的库源文件生成的字节码文件辅助执行程序。

## 配置环境变量

运行java程序有两个不便操作：

1. 用户需要进入jdk/bin目录启动两个.exe文件
2. JVM需要根据路径访问源文件生成的.class文件

因此我们将存放以上文件的路径配置在两个系统环境变量里面：

1. path：Windows查找.exe文件的路径
2. classpath（需要用户新建该变量）: jvm查找.class文件的路径\_.;%JAVA\_HOME%\\lib;%JAVA\_HOME%\\lib\\tools.jar\_,其中\*%JAVA\_HOME%\*为jdk的路径

# 运行java语句的3个途径

## 命令行工具

1. 打开终端窗口
2. 进入编写的java文件（.java）的目录
3. 依次输入以下命令

    javac 文件名.java

    java 文件名
4. 等待执行

## 集成开发环境

### 什么是集成开发环境

集成开发环境,Integrated Development Environment(IDE)是一种用于构建应用程序的软件，可将常用的开发人员工具合并到单个图形用户界面（GUI）中。

ide通常由以下几部分组成：

- 源代码编辑器：一个旨在帮助开发人员轻松编写软件代码的文本编辑器，特色功能包括：视觉提示突出显示语法（**代码高亮**）、特定编程语言的**自动补全**功能、检查正在编写的代码是否存在错误（**预编译**）。
- 本地构建版本自动化：这些实用工具可以在创建软件的本地构建版本时自动执行简单的可重复任务，如将计算机源代码编译成二进制代码、封装二进制代码、运行自动测试。
- 调试器：一个用于测试其他程序的程序，它能以图形方式显示原始代码中的错误位置。

### JAVA常用ide

IntelliJ IDEA、Eclipse、NetBeans。

### ide开发java程序的基础流程

1. new project
2. 创建.java文件

## JShell

Java9新增的交互式编程环境，可以无需类和方法执行java语句，但是不可持久化。

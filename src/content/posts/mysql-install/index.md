---
title: "MySQLInstall"
published: 2023-12-04
updated: 2023-12-05
description: "同时安装MySQL5和MySQL8的教程"
image: "./cover.png"
tags: ["Install", "MySQL"]
category: "MySQL"
draft: false
---

## MySQL安装类型

MySQL分为**安装版**和**免安装版（绿色版本）**

### 安装版

会自己配置好,意味着简单但比较呆板，可操作空间较小。

### zip版

自己选择解压路径后进行配置即可，自己写**my.ini**文件，并通过命令生成初始用户和数据库，比较灵活，需要配置环境变量。

## 安装不同版本的MySQL

由于不同的需求，我需要在有MySQL5的基础上安装MySQL8，MySQL5是安装版，MySQL8是免安装版，遇到了一些问题，下面梳理下每一步的注意思路。

### 先关闭第一个版本的MySQL服务

不关可能会影响后面的初始化，操作如下：

**win**+**r**,输入：services.msc开启服务窗口，找到MySQL服务名，选择停止。

### 解压并新建my.ini文件

- 解压zip文件到不含中文路径的文件夹，文件名应该是mysql-版本号-支持的操作系统，可改名，建议mysql-版本号
- 进入该文件夹（即为下文提到的MySQL安装目录），目录结构为bin、docs……（没有data文件夹）
- 在该文件夹新建my.ini文件，编辑如下内容：

    ```plaintext
    [mysqld]
    # 设置3306端口,由于已经被mysql5占用，因此改为3307
    port=3307
    # 设置mysql的安装目录，为自己解压到的路径
    basedir=D:\\software\mysql-8.0.32-winx64
    # 设置mysql数据库的数据的存放目录，data文件夹它会自行创建，不要自己手动创建
    datadir= D:\\software\mysql-8.0.32-winx64\Data
    # 允许最大连接数
    max_connections=200
    # 允许连接失败的次数。
    max_connect_errors=10
    # 服务端使用的字符集默认为utf8mb4
    character-set-server=utf8mb4
    # 创建新表时将使用的默认存储引擎
    default-storage-engine=INNODB
    # 默认使用“mysql_native_password”插件认证
    #mysql_native_password
    default_authentication_plugin=mysql_native_password
    [mysql]
    # 设置mysql客户端默认字符集
    default-character-set=utf8mb4
    [client]
    # 设置mysql客户端连接服务端时默认使用的3306端口，同第一点，设置为3307
    port=3307
    default-character-set=utf8mb4
    ```

### 安装并初始化

在管理员权限下的命令行界面，在bin目录进行操作：

- 搜索cmd(命令行提示符)，右键，以管理员身份运行
- 输入以下命令

    ```plaintext
    # 进入D盘
    d:
    # 进入bin目录（MySQL安装目录修改为自己电脑的）
    cd D:\001Download\103_MySQL\mysql-8.0.22\bin
    # 安装，服务名设置为MySQL80是为了不和原版本默认的MySQL服务重名
    # --defaults-file是配置文件路径，根据这个配置文件内容进行安装
    mysqld install MySQL80 --defaults-file=“D:\software\mysql-8.0.34\my.ini”
    # 初始化数据文件，生成data文件夹， -insecure会设置root账号无密码
    mysqld --initialize-insecure --user=mysql
    ```
- 该cmd窗口别关

### 启动服务并设置密码

可能是由于已经安装了一个MySQL服务，在第二个MySQL服务右键查看属性会发现可执行文件会默认为第一个安装版本的mysqld.exe文件，需要先进行修改

- **win**+**r**,输入：regedit，进入注册表窗口
- 进入以下路径寻找安装的服务的文件夹：计算机\\HKEY\_LOCAL\_MACHINE\\SYSTEM\\ControlSet001\\Services
- 在本文例子中会找到：计算机\\HKEY\_LOCAL\_MACHINE\\SYSTEM\\ControlSet001\\Services\\MySQL80
- 接着在ImagePath文件中修改可执行文件路径，改为MySQL安装目录中的bin文件夹里面的mysqld.exe文件
- 双击运行bin文件夹里面的mysqld.exe文件，可发现第二个MySQL服务的可执行文件路径已经更改成功
- 接着在安装时的cmd窗口继续进行以下操作

    ```plaintext
    # 启动服务
    net start MySQL80
    # 进入MySQL管理界面，由于有两个MySQL服务，需要选择端口号3307
    mysql -h127.0.0.1 -P3307 -uroot -p
    # 修改密码
    use mysql;
    ALTER user root@'localhost' identified by '123456';
    # 刷新权限
    flush privileges;
    ```

## 删除MySQL

由于各种各样的原因，需要删除MySQL服务，免安装版步骤如下

- 停止服务（如MySQL80）
- 在cmd窗口执行命令：sc delete **服务名(如MySQL80)**
- 在注册表窗口的该路径寻找服务：计算机\\HKEY\_LOCAL\_MACHINE\\SYSTEM\\ControlSet001\\Services
- 将这个文件删除：计算机\\HKEY\_LOCAL\_MACHINE\\SYSTEM\\ControlSet001\\Services\\**服务名（如MySQL80）**
- 重启电脑，就会发现服务窗口中的服务（如MySQL80）已经被删除了，必须重启

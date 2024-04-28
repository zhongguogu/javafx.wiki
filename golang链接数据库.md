Go原生提供了连接数据库操作的支持，在用 Golang进行开发的时候，如果需要在和数据库交互，则可以使用database/sql包。这是一个对关系型数据库的通用抽象，它提供了标准的、轻量的、面向行的接口。

在Go中访问数据库需要用到sql.DB接口：它可以创建语句(statement)和事务(transaction)，执行查询，获取结果。

使用数据库时，除了database/sql包本身，还需要引入想使用的特定数据库驱动。官方不提供实现，先下载第三方的实现，[点击这里](https://link.zhihu.com/?target=https%3A//github.com/golang/go/wiki/SQLDrivers)查看各种各样的实现版本。

本文测试数据库为mysql，使用的驱动为:github.com/go-sql-driver/mysql,需要引入的包为：

"database/sql"
_ "github.com/go-sql-driver/mysql"
解释一下导入包名前面的"_"作用：

import 下划线（如：import _ github/demo）的作用：当导入一个包时，该包下的文件里所有init()函数都会被执行，然而，有些时候我们并不需要把整个包都导入进来，仅仅是是希望它执行init()函数而已。这个时候就可以使用 import _ 引用该包。
### [引用1](https://www.jianshu.com/p/f45d56d0e7ec)
在Spring社区中常常可以通过使用各种组件，例如Spring JDBC、Spring JPA with Hibernate，或者Flyway、Liquidbase这类数据库迁移工具，都能实现类似的功能。
Note：Flyway和Liquidbase都提供数据库的增量迁移功能。当项目中需要管理数据库的增量变动，并且需要快速切换到指定的数据版本时，非常适合使用Flyway和Liquidbase，更多的信息可以参考[http://flywaydb.org/](https://link.jianshu.com/?t=http://flywaydb.org/)和[http://www.liquibase.org/](https://link.jianshu.com/?t=http://www.liquibase.org/)。

源自链接：https://www.jianshu.com/p/f45d56d0e7ec
来源：简书
著作权归作者所有。商业转载请联系作者获得授权，非商业转载请注明出处。

### [引用2](https://baijiahao.baidu.com/s?id=1718558334674150173&wfr=spider&for=pc)
如今，大多数组织都已经在其应用程序中实施了DevOps的CI/CD流程。不过，其数据库的自动化改造似乎尚未跟上时代。为此，我将向您介绍一种能够实现自动化脚本部署的数据库产品--Liquibase。
Liquibase的基本特点
* 自动化数据库的部署脚本。
* 以相同的方式部署到不同的环境中。
* 能够为每次数据库的更改准备好回滚。
* 能够将部署的所有详细信息集中到一处。
* 最少化的部署错误。
* 方便开发人员针对相同的数据库，进行高效的协同编程。
* 审核逐个更改
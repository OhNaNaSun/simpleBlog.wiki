启动： ./mongod --dbpath ../blog/

命令行：mongo

https://cnodejs.org/topic/50285cc1f767cc9a512a2014
[MongoDB的CRUD操作](http://www.cnblogs.com/duke2016/p/5746421.html)

[阮一峰_MongoDB的应用](http://javascript.ruanyifeng.com/nodejs/mongodb.html)
>MongoDB是目前最流行的noSQL数据库之一，它是专为Node开发的。

[官方api](http://mongodb.github.io/node-mongodb-native/2.2/api/Db.html#collection)

👍 [alsotang_Mongodb 与 Mongoose 的使用](http://wiki.jikexueyuan.com/project/node-lessons/mongodb-mongoose.html)

# mongodb

mongodb 这个名词相信大家不会陌生吧。有段时间 **nosql** 的概念炒得特别火，其中 hbase redis mongodb couchdb 之类的名词都相继进入了大众的视野。

**hbase 和 redis 和 mongodb 和 couchdb 虽然都属于 nosql 的大范畴。但它们关注的领域是不一样的。hbase 是存海量数据的，redis 用来做缓存，而 mongodb 和 couchdb 则试图取代一些使用 mysql 的场景。**

mongodb 的官网是这样介绍自己的：

>MongoDB (from "humongous") is an open-source document database, and the leading NoSQL database. Written in C++
开源、文档型、nosql。

其中文档型是个重要的概念需要理解。

* 在 sql 中，我们的数据层级是：数据库（db） -> 表（table） -> 记录（record）-> 字段；
* 在 mongodb 中，数据的层级是：数据库 -> collection -> document -> 字段。这四个概念可以对应得上。

文档型数据这个名字中，“文档”两个字很容易误解。其实这个文档就是 bson 的意思。bson 是 json 的超集，比如 json 中没法储存二进制类型，而 **bson 拓展了类型，提供了二进制支持**。mongodb 中存储的一条条记录都可以用 bson 来表示。所以你也可以认为，**mongodb 是个存 bson 数据的数据库，或是存哈希数据的数据库。**

mongodb 相对于它的竞争对手们来说——比如 couchdb，它的一大优势就是尽可能提供与 sql 对应的概念。之前说了，sql 中的记录对应 mongodb 中的 document，记录这东西是一维的，而 document 可以嵌套很多层。在某些场景下，比如存储一个文章的 tags，mongodb 中的字段可以轻松存储数组类型，而 sql 中就需要设计个一对多的表关系出来。

mongodb 和 mysql 要我选的话，无关紧要的应用我会选择 mongodb，就当个简单的存 json 数据的数据库来用；如果是线上应用，肯定还是会选择 mysql。毕竟 sql 比较成熟，而且各种常用场景的最佳实践都有先例了。

我所在的阿里巴巴数据平台，有各种各样的大数据系统。有些做离线计算，一算就是几个小时，算出来的结果被缓存起来，查询时候就可以实时得到结果，只是数据一致性上，不可避免会有 delay；有些做实时运算，可以在 1s 内从几千万条数据中算出一个复杂条件的结果。但它们都提供了 sql 的接口，也就是说，无论底层他们是如何让几百台机器 mapreduce，都让你可以用已有的 sql 知识进行查询。所以还是选择 sql 省事啊。

这里还有个很好玩的网站：http://www.mongodb-is-web-scale.com/

顺便说说 mongodb 与 redis 的不同。**mongodb 是用来存非临时数据的，可以认为是存在硬盘上，而 redis 的数据可以认为都在内存中，存储临时数据**，丢了也无所谓。对于稍微复杂的查询，redis 支持的查询方式太少太少了，几乎可以认为是 key-value 的。据说 instagram 的数据就全部存在 redis 中，用了好几个几十 G 内存的 aws ec2 机器在存。redis 也是支持把数据写入硬盘的，aof 貌似都过时了，好久没关注了。

mongodb 与 hbase 的区别。如果说你已经在考虑使用 hbase 了的话，应该也不用我介绍它们的区别了吧..

主题所限，就不展开讲了。这之间的选择和权衡，说起来真的是个很大的话题。

我对这方面的话题很感兴趣，如果要讨论这方面话题的话，可以去 https://cnodejs.org/ 发个帖，详细描述一下场景然后 at 我（@alsotang）。
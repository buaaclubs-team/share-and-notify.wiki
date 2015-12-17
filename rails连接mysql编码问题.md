# rails连接mysql编码问题 #
rails解决中文的问题，需要以下之一几点：  
1. 确定mysql数据库编码是utf8  
2. database.yml里面增加encoding：utf8  
3. 确定rhtml文件编码是UTF-8

以上几点中，可能对于正确设置数据库编码格式，不太清楚。下面就主要讲一下，mysql设置数据库编码的格式问题。

- mysql数据库默认的编码格式是latin1，latin1相比于utf8的优点就是占空间比较少，如果数据只有英文和数字的话，推荐使用latin1，它比utf8所占的空间要少，如果数据里用中文，latin1会出现乱码，还是用utf8吧     

- 回到正题，首先登录MySQL输入
`show variables like ‘character%’`查看字符集：  


---------------------------------------------------------
 character_set_client    |  utf8                       
 character_set_connection | utf8                      
 character_set_database  |  latin1                     
 character_set_filesystem | binary                     
 character_set_results   |  utf8                       
 character_set_server   |  utf8                       
 character_set_system   |   utf8                       
 character_sets_dir     |   /usr/share/mysql/charsets/ 
________________________________________________________

character_set_database和character_set_server的默认字符集是latin1

- 这里有一点需要注意，你可以输入mysql命令来设置编码，但是当你退出数据库重进的时候，数据库的编码会重新初始化，你之前的设置也就没有了。所以要从根本上解决这一问题，要修改mysql的初始化配置文件my.cmf中的字符集键值部分，具体步骤如下：

1.在[client]字段里加入  
`default-character-set=utf8`  
2. 在[mysqld]字段里加入  
`character-set-server=utf8`  
3. 在[mysql]字段里加入  
`default-character-set=utf8`

- 之后重启mysql，数据库的编码就全部改成utf8了，但是注意之前创建的数据库编码依旧是latin1的编码格式，对于此，我的解决方式是，删掉之前的数据库，重新创建新的数据库，然后执行之前的迁移就可以了。




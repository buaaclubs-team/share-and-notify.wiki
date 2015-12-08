本文主要讲述在rails中将sqlite3数据库升级为mysql的操作过程，以及将应用部署到puma服务器上的相关操作。
## sqlite3升级为mysql ##
- 在新建rails项目时默认使用sqlite3数据库，可以在建立rails项目时，通过设置相关参数，指定建立以mysql为数据库的rails项目：


>  $ rails new weibo -d mysql

- 言归正传，将原来的rails项目从sqlite3数据库升级为mysql主要需要两步：其一，重写config/database.yml文件；其二,安装mysql2的gem包

1. config/database.yml

>	default: &default` 
	   adapter: mysql2  
	   encoding: utf8   
	   pool: 5  
	   username: root  
	   password:   
	   socket: /var/run/mysqld/mysqld.sock  
	
>	development:  
	  <<: *default    
	  database: cccc_development  

   mysql数据库的配置文件如上，mysql数据库使用mysql2作为适配器，数据库连接池默认为5，如果数据库设置密码了，要把password那一行补上




 
- 安装mysql的gem包  

 >	`gem install mysql2`    
   
   此时会报错，错误内容如下：  

 >  `ERROR: Failed to build gem native extension.`  

   经过一番搜索，发现缺少相关的libraries，在stackoverflow给出的解决方案是:

>  $ sudo apt-get install ruby-mysql libmysqlclient-dev

安装完后，发现还是出现上面的错误，后来发现是mysql gem包的版本问题，在Gemfile文件中，将原来的`gem 'mysql2'` 改为`gem 'mysql2',"~> 0.3.18"`即可

##部署puma服务器##

puma能够处理并发请求，使用多线程机制以及工作者进程，能够更多的利用可用的CPU。在Puma中，使用的前提条件是整个基础代码必须是线程安全的，否则在使用Puma的时候，你只能使用工作者进程进行拓展。


- 将rails应用部署到puma服务器上的方法比较简单，在Gemfile文件中，添加gem包：
  	>gem 'puma'  

 	 执行以下指令：
	>rails s puma

这样就可以将应用部署到puma服务器上了，目前，应用在puma上的运行没有出现什么问题，在之后的压力测试时，会进一步检测。
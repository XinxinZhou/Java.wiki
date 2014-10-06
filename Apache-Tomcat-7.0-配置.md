删除旧版tomcat， 安装tomcat service（计算机-管理-服务里面的服务）

***

1、Tomcat 7.0 的免安装版的配置(假如将Tomcat 解压到C:\Program Files目录，目录结构为：C:\Program Files\apache-tomcat-7.0.42
          1、添加环境变量：在 我的电脑->属性->高级->环境变量
          2、新建系统变量，变量名：CATALINA_HOME  变量值：C:\Program Files\apache-tomcat-7.0.42 (Tomcat 解压到的目录)。
          3、在系统变量  Path的最后面添加%CATALINA_HOME%\lib;%CATALINA_HOME%\lib\servlet-api.jar;%CATALINA_HOME%\lib\jsp-api.jar   注意它们之间的分号，一定是英文的分号。

2、修改startup.bat文件：

在第一行前面加入如下两行－－

SET JAVA_HOME=(JDK目录)

SETCATALINA_HOME=(前面解压后Tomcat的目录)

如果需要使用shutdown.bat关闭服务器的话，也按照上面加入两行。

3、这样，运行startup.bat就可以运行服务器，运行shutdown.bat就可以关闭服务器了。

三 将Tomcat加入服务

1、修改bin目录中的service.bat:

添加下面这些代码：

-----------------------------------------------------------------------------

REM 添加下面的一行

set CATALINA_HOME=(前面解压后Tomcat的目录)

REM 如果从来没有安装过Tomcat，或者保证Services.msc启动服务管理器检查没有Apache Tomcat系统服务，到此你就可以转到第REM 二步了。否则继续往下走重新设置服务的名字，可以自定义服务名称

REM 按照描述修改下面的几行

setSERVICE_NAME=Tomcat7

REM 上面一行，Tomcat7修改成你需要的服务名，这个将是一后使用netstart/stop来操作的服务名称。

setPR_DISPLAYNAME=Apache Tomcat

REM 上面一行，Apache Tomcat改为你需要的显示服务名，这个将显示在服务管理器中。

setPR_DESCRIPTION=Apache Tomcat Server - http://jakarta.apache.org/tomcat

REM 这一行改不改无所谓，是服务的描述，根据自己的喜好决定吧。

-----------------------------------------------------------------------------

2、运行cmd打开控制台，进入Tomat目录/bin文件夹，输入如下命令运行。

service.batinstall

程序提示：The service'Tomcat7（或者你修改一后的SERVICE_NAME）'has been installed

说明服务Tomcat已经被安装成功。

顺便说一下，运行service.batremove可以移除服务。

3、到这里，服务添加成功，运行services.msc，可以看到添加的服务，默认状态下该服务是手动运行的，在他的属性中，将启动类型更改为“自动”，以后机器启动以后Tomcat就在后台启动了。



四 控制台控制服务的命令

启动服务

net Start 服务名

关闭服务

net stop 服务名

打开服务浏览器输入http://localhost:8080 看到tomcat就成功了

***

启动apacheTomcat服务. 在eclipse里添加tomcat路径，新建一个server，即可。
在eclipse里运行tomcat时，不可在外部再运行tomcat.

注意开机不要自启tomcat.
(严重: Error starting endpoint  
java.lang.Exception: Socket bind failed: [730048] ?????????×???(Э?é/???????/???)????í??  
 at org.apache.tomcat.util.net.AprEndpoint.init(AprEndpoint.java:649)  
 at org.apache.tomcat.util.net.AprEndpoint.start(AprEndpoint.java:756)) 
常见错误，即开启了外部tomcat再启动eclipse内部tomcat，端口被占用。
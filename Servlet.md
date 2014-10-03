Servlet需要的包在apache tomcat安装路径下的conf文件夹中。

Traditionally, the way to handle a problem such as allowing an Internet client to
update a database is to create an HTML page with text fields and a “submit” button.
The user types the appropriate information into the text fields and presses the
“submit” button. 
传统的允许一个网络客户端去修改数据库的方式是，创建一个HTML页面，让用户在页面上输入合适的信息，然后提交。数据通过URL来提交
The data is submitted along with a URL that tells the server what to
do with the data by specifying the location of a Common Gateway Interface (CGI)
program that the server runs, providing the program with the data as it is invoked.
通过制定在服务器上运行的CGI的位置，并提供给改程序需要的数据，来提交data。

It would be ideal to go to a completely Java-based solution to this problem—an
applet on the client side to validate and send the data, and a servlet on the server side
to receive and process the data. 
最理想的方式就是在客户端建立一个applet验证并发送数据，在服务端建立一个servlet接受并处理数据。

Because servlets provide an excellent solution for server-side programming support,
they are one of the most popular reasons for moving to Java. 

**The basic servlet**
* `public interface Servlet {`
*  `public void init(ServletConfig config) throws ServletException;`
*  `public ServletConfig getServletConfig();`
*  `public void service(ServletRequest req, ServletResponse res)`
*  `throws ServletException, IOException;`
*  `public String getServletInfo();`
*  `public void destroy();`
* `}`

The HttpServlet class is an extension of GenericServlet and is designed specifically to handle the HTTP protocol— HttpServlet is the one that you’ll use most of the time.

cookie, session tracking, can track a client.

Shopping cart. If you buy groceries online, for example, you want a session to be confined to the period from when you first add an item to “my shopping cart” to the point where you check out. Each item you add to the shopping cart will result in a new HTTP connection, which has no knowledge of previous connections or items in the shopping cart. (每加一样东西进购物车，就需要创建一个新的HTTP连接，然而，新的链接并不知道购物车里的东西) 
To compensate for this lack of information, the mechanics supplied by the cookie specification allow your servlet to perform session tracking.（为了补偿缺失的信息，可以使用cookie实现session tracking）.

A servlet Session object lives on the server side of the communication channel; its goal is to capture useful data about this client as the client moves through and interacts with your Web site. This data may be pertinent for the present session, such as items in the shopping cart, or it may be data such as authentication information
that was entered when the client first entered your Web site, and which should not have to be reentered during a particular set of transactions.(Servlet session 对象存在于通讯通道的服务器端，它的目的是获取客户端有用的数据.这个数据可能与当前的session相关，例如购物车里的东西；也可能是一些客户端进入你的网站的时候带来的认证信息，并且在特定的事务集合里，这些数据不需要再进入服务端。) 

The Session class of the servlet API uses the Cookie class to do its work. However, all the Session object needs is some kind of unique identifier stored on the client and passed to the server. Web sites may also use the other types of session tracking but these mechanisms will be more difficult to implement as they are not encapsulated
into the servlet API (that is, you must write them by hand to deal with the situation when the client has disabled cookies). （服务端API的session类用cookie类来实现这些工作。然而，seesion对象需要的是一些存在于客户端并传递到服务端的独一无二的标示符.）

在eclipse里新建servlet项目，会自动生成构造函数, doGet(), doPost()函数. doGet()里可以添加语句输出内容到页面上，例如:
* `protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException`
*  `{`
* 	`// TODO Auto-generated method stub`
* 	`PrintWriter out = response.getWriter();`
*         `out.println("Hello world!");`
*         `response.setContentType("text/html");`
*         `out.print("<HEAD><TITLE>");`
*         `out.print("A server-side strategy");`
*         `out.print("</TITLE></HEAD><BODY>");`
*         `out.print("<h1>Servlets Rule! " + i++);`
*         `out.print("</h1></BODY>");`
*         `out.close();`
* `}`


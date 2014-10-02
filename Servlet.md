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
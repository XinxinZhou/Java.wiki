传统的网络通信方法很繁杂(socket, channel, url等)， 最好的通信方式是将两台机器之间的通信看作：一个对象正好在另一台机器上，而本机可以发送消息给该对象，并获得返回值。　Java RMI 实现了这种机制。

RMI 大量依赖于接口， 当我们创建一个远程对象时，我们会用接口来隐藏该对象的细节。 当我们引用该对象时，实际上我们获得的是该对象接口的引用。 当我们创建远程接口时，要注意：
* 远程接口一定是public的。
* 远程接口一定要继承 java.rmi.Remote.
* 远程接口里的每个方法必须声明 java.rmi.RemoteException.
* 作为参数或者返回值的远程对象，必须声明为接口，而不是类。
* eg:

* `import java.rmi.*;`
* `public interface PerfectTimeI extends Remote {`
*  `long getPerfectTime() throws RemoteException;`
* `}`

·如何实现远程接口
* 服务器端必须包含一个继承 UnicastRemoteObject 并且实现remote Interface的类。 这个类允许拥有其他方法，但是只有在远程接口里的方法可以被客户端访问(因为客户端只能获得接口的应用，不能获得实现该接口的类)。
* 你必须显式地为远程对象定义构造函数，哪怕只是定义一个调用基类构造函数的默认构造函数.(必须显式地写出构造函数，因为要抛出RemoteException).



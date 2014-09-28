http://docs.oracle.com/javase/8/docs/api/

java中，接口内定义的所有方法都是public

java抽象类可以没有抽象方法，但是如果一个类定义了抽象方法，则一定要声明为抽象类。抽象类不可以直接实例化。

public：所有类都可访问。
protected：继承访问权限。基类通过protected把访问权限赋予派生类而不是所有类，
另外，protected也提供包访问权限，也就是说，相同包内的其他类可以访问protected元素。
private：除了包含这个成员的类外，其他任何类都无法访问这个成员。

对于类访问权限来说，
仅有两个选择：包访问权限或public。
类既不可以是private的，也不可以是protected的，但内部类是个特例，一个内部类可以是private或protected的。

**内部类**
* `public class TimerTest {`
* 	`public static void main(String args[]) {`
* 		`Timer timer = new Timer();`
* 		`TimerTest timertest = new TimerTest();`
* 		`TimerTest.Task task = timertest.new Task();`
* 		`timer.schedule(task, 600);`
* 	`}`
* 	`class Task extends TimerTask {`
* 		`public void run() {`
* 			`System.out.println("1234567");`
* `                       //  System.gc();`
*                        `//  或者 System.exit(0); 才能终止timer，否则不知道要等多久`
* 		`}`
* 	`}	  `
* `}`

//JDK1.7 有效
public synchronized void increment() {
		lock.lock();
		try {
			p.incrementX();
			p.incrementY();
			store(getPair());
		} finally {
			lock.unlock();
		}
	}
//JDK1.7 无效
	public void increment() {
		Pair temp;
		lock.lock();
	try {
		p.incrementX();
		p.incrementY();
		temp = getPair();
	} finally {
		lock.unlock();
	}
	store(temp);
	}
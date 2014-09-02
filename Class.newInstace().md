Class.newInstance() 只能调用无参构造器，所以Class必须要有无参构造器。
``class Toy {
//	Toy() {	}
	Toy(int i) { }
	
}

class FancyToy extends Toy {
	FancyToy() { super(1); }
}

public class Practice {
	static void printInfo(Class cc) {
		System.out.println("Class name: " + cc.getName() + " is interface? [" + cc.isInterface() + "]");
	}
	public static void main(String[] args) {
/**测试RTTI
 * */
		Class c = null;	
		try {
			c = Class.forName("FancyToy");		
		} catch (ClassNotFoundException e) {
			System.out.println("Cannot find Class.");
		}			
		printInfo(c);
		Class<?> up = c.getSuperclass();
		Object obj = null;
		try {
			**obj = up.newInstance();**
		} catch (InstantiationException e) {
			System.out.println("Cannot Instaiate");
		} catch (IllegalAccessException e) {
			// TODO Auto-generated catch block
			System.out.println("Cannot Access");
			e.printStackTrace();
		}
		printInfo(obj.getClass());	
	}
}

Exception in thread "main" java.lang.NullPointerException
	at Practice.main(Practice.java:36) //obj没法初始化
> 
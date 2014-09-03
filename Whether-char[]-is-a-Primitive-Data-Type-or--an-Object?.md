   Thinking in Java.

      static boolean objCheck(char[] c) {
		try {
			if(c.getClass().newInstance() != null)
				return true;
		} catch(InstantiationException e) {
			return false;
		} catch (IllegalAccessException e) {
			// TODO Auto-generated catch block
			return false;
		}
		return false;
	}

     public static void main(String[] args) {
     char[] c = {'a','b'};
 		if(objCheck(c))
			System.out.println("yes");
		else
			System.out.println("no");
		
		if(c.getClass().isPrimitive())
			System.out.println("yes P");
		else
			System.out.println("no P");
		Class cc = c.getClass();
		System.out.println(cc.getCanonicalName());
		System.out.println(cc.getSimpleName());
		System.out.println(cc.getSuperclass());
 }

Console:
char[]
char[]
class java.lang.Object

which means char[] extends Class Object, and itself should be an Object.
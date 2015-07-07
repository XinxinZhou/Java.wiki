Ch2 
static factory method (different concept from static factory design pattern) are not required to create a new object each time they're invoked.

public static Boolean valueOf(boolean b) {
return b ? Boolean.TRUE : Boolean.FALSE;
}


Boolean.valueOf(boolean) method illustrates this technique: it never creates an object. 

eg: java.util.Collections


Main(String[] args), 参数String[] args 表示命令行参数，作用是接收命令行输入参数的，命令行的参数之间用空格隔开。

* `/**`
* `* 打印main方法中的输入参数 `
* `*/ `
* `public class TestMain { `
*     `public static void main(String args[]){ `
*         `System.out.println("打印main方法中的输入参数！"); `
*         `for(int i=0;i<args.length;i++){ `
*             `System.out.println(args[i]); `
*         `} `
*     `} `
* `}`
*  
* `执行方法和运行结果`
* `D:\Study\basetest\src>javac TestMain.java `

* `D:\Study\basetest\src>java TestMain 1 2 3 `
* `打印main方法中的输入参数！ `
* `1 `
* `2 `
* `3 `

static代码块的内容会在main调用前调用。

`public class FileTest {`

	public static void main(String[] args) {
		System.out.println("mainHelloWorld");
	}
	
	static {
		System.out.println("HelloWorld");
	}
`}`

`output:`
`HelloWorld`
`mainHelloWorld`
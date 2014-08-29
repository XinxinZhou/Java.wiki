StringBuilder比StringBuffer更高效，而StringBuffer 比 String 更高效， 当使用String 类型做拓展操作，会生成多个无用变量，例如：

  String s = null;
  for(int i = 0; i < 100; i++) {
     s += "a";
  }

每执行一直 “+” 连接操作，就会产生一个StringBuilder对象，然后append后销毁。下次循环再次生成StringBuilder对象，然后append 字符串，直到循环结束。
如果直接使用StringBuilder对象进行append的话，可以节省n-1次创建和销毁对象。

但是StringBuilder 不适用于多个线程。而Java.lang.StringBuffer 线程安全的可变字符序列。类似于 String 的字符串缓冲区，但不能修改。可将字符串缓冲区安全地用于多个线程。可以在必要时对这些方法进行同步，因此任意特定实例上的所有操作就好像是以串行顺序发生的，该顺序与所涉及的每个线程进行的方法调用顺序一致。
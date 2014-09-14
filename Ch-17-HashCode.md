* hash code, produced by the hashCode( ) method (in computer science parlance, this is the hash function) defined in Object and presumably overridden by your class.
* The fastest structure in which to store a group of elements is an array, so that will be used for representing the key information
用 hashCode() 返回键的散列码，用数组来存，因为效率最高。而数组的容量是固定的，我们希望在Map中保存数量不确定的值。
解决的方法是： 不同的键可以产生相同的下标，也就是说，可能会有冲突（collision）. 于是，数组大小就不重要了，任何键总能在数组中找到它的位置。 
于是查找一个值的过程首先就是计算散列码，然后用散列码查询数组。如果能够保证没有冲突，就说明有了一个完美的散列函数。但这只是特列，通常，冲突由外部链接处理： 数组并不直接保存值，而是保存值的list。然后对list中的值采用equals()方法进行先行查找。


使用AbstractMap，需要实现entrySet()方法. 并定义自己的EntrySet类. 至于如何实现entrySet()与EntrySet，可以参考HashMap源码的实现形式。 
（引用自: [HashMap学习](http://410063005.iteye.com/blog/1677023)）

* `import java.util.*;`

* `public class SlowMap<K, V>  extends AbstractMap<K,V>{`
* 	
* 	`List<K> keys = new ArrayList<K>	();`
* 	`List<V> values = new ArrayList<V> ();`
* `//	Set<Map.Entry<K, V>> set = new HashSet<Map.Entry<K,V>> ();`
* `//	EntrySet entries = new EntrySet();`
* 	`@Override`
* 	`public Set<java.util.Map.Entry<K, V>> entrySet() {`
* 		`// TODO Auto-generated method stub	`
* `//		Iterator<K> ki = keys.iterator();`
* `//		Iterator<V> vi = values.iterator();`
* `//		while(ki.hasNext())`
* `//		{`
* `//			set.add(new MapEntry<K,V> (ki.next(), vi.next()));			`
* `//		}`
* `//		return set;`
* 		`return new EntrySet();`
* 	`}`
* 		
* 	`public V put(K key, V value) {`
* 		`V oldValue = get(key);`
* 		`if(!keys.contains(key)) {`
* 			`keys.add(key);`
* 			`values.add(value);	`
* 		`} else`
* 			`values.set(keys.indexOf(key), value);`
* 		`return oldValue;		`
* 	`}`
* 	
* 	`public V get(Object key) {`
* 		`if(!keys.contains(key)) `
* 			`return null;`
* 		`return values.get(keys.indexOf(key));`
* 		
* 	`}`
* 	
* 	`public V remove(Object key){`
* 		`if(keys.contains(key)){`
* 			`values.remove(keys.indexOf(key));`
* 			`keys.remove(keys.indexOf(key));`
* 		`}`
* 		`return null;`
* 	`}`
* 	
* 	`private class EntrySet extends AbstractSet<Map.Entry<K,V>> {`
* 		`public int size() { return keys.size(); }`
* 		`public Iterator<Map.Entry<K,V>> iterator() {`
* 			`return new Iterator<Map.Entry<K,V>>() {`
* 				`private int index = -1;`
* 				`public boolean hasNext() {`
* 					`return index < keys.size() - 1; `
* 				`}`
* 				`@SuppressWarnings({ "unchecked", "rawtypes" })`
* 				`public Map.Entry<K,V> next() {`
* 					`int i = ++index;`
* 					`return new MapEntry(`
* 					`keys.get(i), values.get(i));	 `
* 				
* 				`}`
* 				`public void remove() {`
* 					`System.out.println("removing+ " + index + ", "+keys.get(index));`
* 					`keys.remove(index);`
*     					`values.remove(index--);		`
*     					
* 				`}							`
* 			`};`
* 		`}		`
* 		
* 	`}	`
* 	
* 	
* 	
* 	`class MapEntry<K,V> implements java.util.Map.Entry<K, V> {`
* 		
* 		`K entryKey;`
* 		`V entryValue; `
* 		
* 		`public MapEntry(K key, V value) {`
* 			`// TODO Auto-generated constructor stub`
* 			`entryKey = key;`
* 			`entryValue = value;	`
* 		`}`

* 		`@Override`
* 		`public K getKey() {`
* 			`// TODO Auto-generated method stub`
* 			`return entryKey;`
* 		`}`

* 		`@Override`
* 		`public V getValue() {`
* 			`// TODO Auto-generated method stub`
* 			`return entryValue;`
* 		`}`

* 		`@Override`
* 		`public V setValue(V value) {`
* 			`// TODO Auto-generated method stub`
* 			`V result = entryValue;`
* 			`entryValue = value;			`
* 			`return result;`
* 			
* 		`}`
* 		
* 		`//^ 异或运算，计算hashcode`
* 		`public int hashCode() {`
* 			`return (entryKey==null ? 0 : entryKey.hashCode()) ^ (entryValue == null ? 0 : entryValue.hashCode());`
* 		`}`
* 		
* 		`public void remove(K key) {`
* 			`System.out.println("removing: " +key);`
* 			`if(keys.contains(key)){`
* 				`keys.remove(keys.indexOf(key));`
* 				`values.remove(keys.indexOf(key));`
* 			`}`
* 		`}`
* 		
* 		`public boolean equals(Object o) {`
* 			`if(!(o instanceof MapEntry)) return false;`
* 			`MapEntry me = (MapEntry) o;`
* 			`return`
* 				`( entryKey == null ? me.getKey() == null : entryKey.equals(me.getKey()) ) &&`
* 				`( entryValue == null ? me.getValue() == null : entryKey.equals(me.getValue()));`
* 		`}`
* 		
* 		
* 		
* 	`}`
* 	

* `}`
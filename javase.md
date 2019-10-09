
# 2. javase

## 2.1 集合
关于集合的类图和继承关系这里不再赘述，不懂的请自行百度。这里主要分析的集合类有`Vector`、`TreeSet`、`HashMap`、`HashTable`、`TreeMap`，和`concurrent`包下的并发集合类。

先对集合框架做一个整体上的介绍：

- 顶层接口为`Collection` 和 `Map`,`Collection`的子接口有 `Set`、`list`、`Queue`
- `Collection`的子接口有 `Set`和`list`,Map的实现有 `HashMap TreeMap LinkedHashMap` 等

关于集合我会依次介绍以下几个知识点：泛型、迭代模式、扩容机制、各个集合特点介绍

### 2.1.1泛型
泛型的观念是类型参数化，直白的说就是将类型作为参数来使用，但实际上Java泛型是一种“伪泛型”——它的泛型概念只存在于编译期，在jvm中不存在泛型这种概念，被编译转成机器码后泛型被擦除成原始类型。我们以 `ArrayList` 为例：
```java
public class ArrayList<E> extends AbstractList<E>
        implements List<E>, RandomAccess, Cloneable, java.io.Serializable
{
public boolean add(E e) {
        ensureCapacityInternal(size + 1);  // Increments modCount!!
        elementData[size++] = e;
        return true;
    }
}
```
现在我 new 一个list `List<String> test=new ArrayList<>()` ，`ArrayList` 类编译过后你可以理解成它变成了这样：
```java
public class ArrayList extends AbstractList
        implements List, RandomAccess, Cloneable, java.io.Serializable
{
public boolean add(Object e) {
        ensureCapacityInternal(size + 1);  // Increments modCount!!
        elementData[size++] = e;
        return true;
    }
}
```
相当于泛型只起到占位符的作用和给编译器检查类型的作用，当然这里的实现涉及到了 `泛型擦除` `泛型上下限` `桥接方法` 等的概念。这里控制文章的篇幅就不做介绍，感兴趣的自行百度。这就是伪泛型，在jvm里面它根本不知道有T这个东西。它和真正的泛型比起来是有差异的，在反射机制中提现的尤为明显，这个差异性留给小伙伴们去深入思考。

### 2.1.2 集合迭代器
我们知道遍历集合可以使用它的迭代器，这里的设计模式就是迭代器模式，我们对它的迭代器模式进行简单的分析。以Arraylist为例，在AarrayList里面有个内部类，它长这样：
```java
 private class Itr implements Iterator<E> {
        int cursor;       // index of next element to return
        int lastRet = -1; // index of last element returned; -1 if no such
        int expectedModCount = modCount;

        Itr() {}
        ......
}
```
这个就是它的迭代器， Itr 内部定义了三个 int 型的变量：cursor、lastRet、expectedModCount；

- cursor 表示下一个元素的索引位置，lastRet 表示上一个元素的索引位置；

- modCount 用于记录 ArrayList 集合的修改次数；

- expectedModCount预期被修改的次数；

### 2.1.3 扩容

java8以前的扩容机制和java8的扩容

### 2.1.4各个集合的简单介绍
hashmap的优化 vector并不安全 并发包下的集合原理。

## 2.3 nio

## 2.4 java8 新特性

## 2.5 其他


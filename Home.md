# Retrofit中的设计模式以及在Android源码中的使用
本篇主要对Retrofit网络框架中用到的设计模式做一个总结，并结合Android源码了解这些设计模式在源码中都是怎么用的……
## Builder模式
### 定义：
将一个复杂的构建与它的表示分离，使得同样的构建可以创建不同的表示。
### 使用场景：
1. 相同的方法不同的执行顺序产生不同的结果； 
1. 多个部件都可以装配到一个对象中，但产生的结果不同；
1. 产品类非常复杂，或者产品类中的调用顺序不同产生了不同的效能，这个时候使用建造者模式非常合适；<br>

Retrofit对象的创建就是使用Builder模式<br>
`Retrofit retrofit = new Retrofit.Builder().client(client)
                .addConverterFactory(GsonConverterFactory.create())
                .addCallAdapterFactory(RxJava2CallAdapterFactory.create())
                .baseUrl(getHost(mBaseType)).build();`
### Android源码中的使用
在Android源码中，我们最常用到的Builder模式就是AlertDialog.Builder， 使用该Builder来构建复杂的AlertDialog对象。
## 代理模式
这里我们讨论Android中的AIDL，它运用的就是代理模式
### 定义：
### 使用场景：
### 在Android源码中的使用
## 工厂模式
通过addCallAdapterFactory()可以很方便的让Retrofit支持RxJava特性，而通过addConverterFactory()可以自定义配置们想要的转换器，让我们可以将请求数据结果转换成我们想要的任意类型。
### 定义：
### 使用场景：
### 在Android源码中的使用
## 适配器模式
CallAdapter就是来适配OkHttpCall实例的，结合上面的代码来说的话在调用CallAdapter.adapt方法时OkHttpCall实例会作为参数传递给adapt方法从而交给CallAdapter去进行适配。适配器模式将一个接口转换成客户端希望的另一个接口，使接口本不兼容的类可以一起工作。
### 定义：
### 使用场景：
### 在Android源码中的使用
## 策略模式
完成一项任务，往往可以有多种不同的方式，每一种方式称为一个策略，我们可以根据环境或者条件的不同选择不同的策略来完成该项任务。针对这种情况，一种常规的做法是将多个策略写在一个类中，通过if…else或者switch等条件判断语句来选择具体的算法。这种方式实现简单、快捷，但维护成本很高，当添加新的策略时，需要修改源代码，这违背了开闭原则和单一原则。仍以CallAdapter为例，不同的CallAdapter代表着不同的策略，当我们调用这些不同的适配器的方法时，就能得到不同的结果，这就是策略模式。<br>
Retrofit中使用的地方：
> `public abstract CallAdapter<?> get(Type returnType, Annotation[] annotations, Retrofit retrofit);`
> `<R> T adapt(Call<R> call);`
### 定义：
### 使用场景：
1. 针对同一类型问题的多种处理方式，仅仅是具体行为有差别时。
1. 需要安全的封装多种同一类型的操作时。
1. 出现同一抽象多个子类，而又需要使用if-else 或者 switch-case来选择时。
### 在Android源码中的使用
Android动画中的插值器就是使用策略模式。这里以LinearInterpolator和CycleInterpolator为例：
* LinearInterpolator <br>
`public float getInterpolation(float input) {
      return input;
  }`
* CycleInterpolator <br>
`public float getInterpolation(float input) {
      return (float)(Math.sin(2 * mCycles * Math.PI * input));
  }`
## 原型模式
原型模式是一种创建型模式，主要用于对象复制。使用原型模式创建对象比直接new一个对象在性能上要好的多，因为Object类的clone方法是一个本地方法，它直接操作内存中的二进制流。使用原型模式的另一个好处是简化对象的创建，使得创建对象就像在编辑文档时的复制粘贴。基于以上优点，在需要重复地创建相似对象时可以考虑使用原型模式。比如需要在一个循环体内创建对象，假如对象创建过程比较复杂或者循环次数很多的话，使用原型模式不但可以简化创建过程，而且可以使系统的整体性能提高很多。
### 定义：
### 使用场景：
### 在Android源码中的使用
`@Override 
public OkHttpCall<T> clone() {
    return new OkHttpCall<>(serviceMethod, args);
}`



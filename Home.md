# Retrofit中的设计模式以及在Android源码中的使用
本篇主要对Retrofit网络框架中用到的设计模式做一个总结，并结合Android源码了解这些设计模式在源码中都是怎么用的……
## Builder模式
首先，对于Builder模式的定义：将一个复杂的构建与它的表示分离，使得同样的构建可以创建不同的表示。<br>
其次，是Builder模式的使用场景。<br>
1. 相同的方法不同的执行顺序产生不同的结果
1. 多个部件都可以装配到一个对象中，但产生的结果不同<br>

Retrofit对象的创建就是使用Builder模式<br>
`Retrofit retrofit = new Retrofit.Builder()
    .baseUrl("http://ittiger.cn")
    .addConverterFactory(GsonConverterFactory.create())
    .build();`
## 代理模式
## 工厂模式
## 适配器模式
## 策略模式



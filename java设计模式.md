  最近把设计模式整理了一下，除了设计模式的介绍以及简单demo实现之外，还举例介绍了设计模式在spring中的应用（对应模式代码工程中会有spring文件夹）。
  了解设计模式之前，我们简单说下设计模式的六大原则（此处不展开解释这些原则的定义了）：  
  1. 单一职责原则
  2. 里氏替换原则
  3. 依赖倒置原则
  4. 接口隔离原则
  5. 迪米特法则
  6. 开闭原则

  设计模式大致可以分为三大类：<br/>
  ## 创建型：（共5种）  
  ...                             
    [一、单例模式(Singleton)](#1)<br/>
    [二、原型模式(Prototype)](#2)<br/>
    [三、建造者模式(Builder)](#3)<br/>
    [四、工厂方法模式(Factory Method)](#4)<br/>
    [五、抽象工厂模式(Abstract Factory)](#5)<br/>
    [简单工厂模式(不属于gof-23)](#simple)<br/>
  
  
  <h3 id="1">一、单例模式(Singleton) </h3>
&emsp;&emsp;一个类在全局只有一个实例。在spring中，我们在getBean()的时候，就会通过beanFactory去执行doGetBean(),然后里面有个getSingleton(beanName)方法，大家可以看下DefaultSingletonBeanRegistry.getSingleton(beanName)方法。spring先从容器内存中查找，没有的话就双重null判断以及加锁来创建单例，并且放入容器内存中。
  <h3 id="2">二、原型模式(Prototype) </h3>
&emsp;&emsp;通过复制一个已经存在的实例来创建新的实例。在spring中，我们可以参考下多例。
  <h3 id="3">三、建造者模式(Builder) </h3>
&emsp;&emsp;todo。。。。。。
  <h3 id="4">四、工厂方法模式(Factory Method) </h3>  
&emsp;&emsp;定义一个创建对象的接口，由不同的接口实现类去创建不同的对象。即具体的工厂去创建具体的产品对象。在spring中，FactoryBean就是典型的工厂方法模式，由实现该接口的具体类，来完成具体bean实例化的逻辑。
  <h3 id="5">五、抽象工厂模式(Abstract Factory) </h3>
&emsp;&emsp;对一组具有相同主题的工厂进行封装（产品族）。比如生产笔记本电脑的工厂，我们如果使用工厂模式，那么可能会有cpu工厂，显示屏工厂，键盘工厂。但是如果使用抽象工厂模式的话，那么就是一个电脑工厂，电脑工厂包含了cpu,显示屏，键盘等。
  <h3 id="simple"> 简单工厂模式(不属于gof-23) </h3>
&emsp;&emsp;一个工厂类根据传入的参数，动态决定创建哪一个产品类。不属于23种GOF设计模式。<font color="red">spring中的BeanFactory就是简单工厂模式的应用。但是spring的ioc通过反射来实现，需求变动时不需要重新编译代码。而简单工厂在新增一个产品的时候，需要修改代码重新编译</font>
  

   
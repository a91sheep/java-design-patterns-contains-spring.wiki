  最近把设计模式整理了一下，除了设计模式的介绍以及简单demo实现之外，还举例介绍了设计模式在spring中的应用。
  了解设计模式之前，我们简单说下设计模式的六大原则（此处不展开解释这些原则的定义了）：  
  1. 单一职责原则
  2. 里氏替换原则
  3. 依赖倒置原则
  4. 接口隔离原则
  5. 迪米特法则
  6. 开闭原则

  设计模式大致可以分为三大类：
  # 创建型
    ## <font color="blue">一、[单例模式(Singleton)](#1)</font>
    ## <font color="blue">二、[原型模式(Prototype)](#2)</font>
    ## <font color="blue">三、[生成器模式(Builder)](#3)</font>
    ## <font color="blue">四、[工厂方法模式(Factory Method)](#4)</font>
    ## <font color="blue">五、[抽象工厂模式(Abstract Factory)](#5)</font>
    ## <font color="blue">[简单工厂模式(不属于gof-23)](#simple)</font>
  
  
  <h2 id="1">一、单例模式(Singleton) </h2>
 
  <h2 id="1">二、原型模式(Prototype) </h2>
  <h2 id="1">三、生成器模式(Builder) </h2>
  <h2 id="1">四、工厂方法模式(Factory Method) </h2>
  <h2 id="1">五、抽象工厂模式(Abstract Factory) </h2>
  <h2 id="1"> 简单工厂模式(不属于gof-23) </h2>
  一个工厂类根据传入的参数，动态决定创建哪一个产品类。不属于23种GOF设计模式。<font color="red">spring中的BeanFactory就是简单工厂模式的应用。但是spring的ioc通过反射来实现，需求变动时不需要重新编译代码。而简单工厂在新增一个产品的时候，需要修改代码重新编译</font>
  

   
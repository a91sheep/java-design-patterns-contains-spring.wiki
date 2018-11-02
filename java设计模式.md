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

### 一. [单例模式(Singleton)](#1)

### 二. [原型模式(Prototype)](#2)

### 三. [建造者模式(Builder)](#3)

### 四. [工厂方法模式(Factory Method)](#4)

### 五. [抽象工厂模式(Abstract Factory)](#5)  
  
### . [简单工厂模式(不属于gof-23)](#simple)
                             
## 结构型：（共7种）  
  
### 六. [适配器模式(Adapter)](#6)   
  
### 七. [代理模式(Proxy)](#7)  
  
### 八. [组合模式(Composite)](#8)  
  
### 九. [外观模式(Facade)](#9)  
  
### 十. [桥接模式(Bridge)](#10)  
  
### 十一. [享元模式(Flyweight)](#11)  
  
### 十二. [装饰模式(Decorator)](#12)  
  
## 行为型：（共11种）  
  
### 十三. [观察者模式(Observer)](#13)  
  
### 十四. [策略模式(Strategy)](#14)  
  
### 十五. [命令模式(Command)](#15)  
  
### 十六. [迭代器模式(Iterator)](#16)  
  
### 十七. [模版方法模式(Template Method)](#17)  
  
### 十八. [解释器模式(Interpreter)](#18)  
  
### 十九. [访问者模式(Vistor)](#19)  
  
### 二十. [备忘录模式(Memento)](#20)  
  
### 二十一. [中介者模式(Mediator)](#21)  
  
### 二十二. [责任链模式(Chain of Responsibility)](#22)  
  
### 二十三. [状态模式(State)](#23)  
  
  

<h3 id="1">一、单例模式(Singleton) </h3>
&emsp;&emsp;一个类在全局只有一个实例。在spring中，我们在getBean()的时候，就会通过beanFactory去执行doGetBean(),然后里面有个getSingleton(beanName)方法，大家可以看下DefaultSingletonBeanRegistry.getSingleton(beanName)方法。spring先从容器内存中查找，没有的话就双重null判断以及加锁来创建单例，并且放入容器内存中。
  <h3 id="2">二、原型模式(Prototype) </h3>
&emsp;&emsp;通过复制一个已经存在的实例来创建新的实例。在spring中，我们可以参考下多例。
  <h3 id="3">三、建造者模式(Builder) </h3>
&emsp;&emsp;对复杂对象的创建过程进行抽象，确认创建步骤，具体实现由子类实现。外部人员只需要知道想要什么产品，然后交由具体的创建者去创建。  
  <h3 id="4">四、工厂方法模式(Factory Method) </h3>  
&emsp;&emsp;定义一个创建对象的接口，由不同的接口实现类去创建不同的对象。即具体的工厂去创建具体的产品对象。在spring中，FactoryBean就是典型的工厂方法模式，由实现该接口的具体类，来完成具体bean实例化的逻辑。
  <h3 id="5">五、抽象工厂模式(Abstract Factory) </h3>
&emsp;&emsp;对一组具有相同主题的工厂进行封装（产品族）。比如生产笔记本电脑的工厂，我们如果使用工厂模式，那么可能会有cpu工厂，显示屏工厂，键盘工厂。但是如果使用抽象工厂模式的话，那么就是一个电脑工厂，电脑工厂包含了cpu,显示屏，键盘等。
  <h3 id="simple"> 简单工厂模式(不属于gof-23) </h3>
&emsp;&emsp;一个工厂类根据传入的参数，动态决定创建哪一个产品类。不属于23种GOF设计模式。<font color="red">spring中的BeanFactory就是简单工厂模式的应用。但是spring的ioc通过反射来实现，需求变动时不需要重新编译代码。而简单工厂在新增一个产品的时候，需要修改代码重新编译。
  <h3 id="6">六、适配器模式(Adapter) </h3>  
&emsp;&emsp;适配器的功能就是将一种接口改造成另外一种接口。在spring中也有多处应用了适配器模式。以我最近再看的spring aop为例子。在JdkDynamicAopProxy的回调方法invoke()中，有一个List&lt;Object&gt; chain = this.advised.getInterceptorsAndDynamicInterceptionAdvice(method, targetClass)来获取增强的拦截器链。
<pre><code>
public List<Object> getInterceptorsAndDynamicInterceptionAdvice(Method method, Class&lt;?&gt; targetClass) {
		MethodCacheKey cacheKey = new MethodCacheKey(method);
		List&lt;Object&gt; cached = this.methodCache.get(cacheKey);
		if (cached == null) {
                        //我们看下这个方法的实现
			cached = this.advisorChainFactory.getInterceptorsAndDynamicInterceptionAdvice(
					this, method, targetClass);
			this.methodCache.put(cacheKey, cached);
		}
		return cached;
	}
</code></pre>
&emsp;&emsp;为了简单起见，直接跳到getInterceptorsAndDynamicInterceptionAdvice()里面的MethodInterceptor[] interceptors = registry.getInterceptors(advisor)这行代码，进入DefaultAdvisorAdapterRegistry.getInterceptors(Advisor advisor)
<pre><code>
@Override
	public MethodInterceptor[] getInterceptors(Advisor advisor) throws UnknownAdviceTypeException {
		List&lt;MethodInterceptor&gt; interceptors = new ArrayList&lt;MethodInterceptor&gt;(3);
		Advice advice = advisor.getAdvice();
		if (advice instanceof MethodInterceptor) {
			interceptors.add((MethodInterceptor) advice);
		}
		for (AdvisorAdapter adapter : this.adapters) {
			if (adapter.supportsAdvice(advice)) {
                                //这一步把advisor适配成了MethodInterceptor
				interceptors.add(adapter.getInterceptor(advisor));
			}
		}
		if (interceptors.isEmpty()) {
			throw new UnknownAdviceTypeException(advisor.getAdvice());
		}
		return interceptors.toArray(new MethodInterceptor[interceptors.size()]);
	}
</code></pre> 
&emsp;&emsp;我们以前置增强为例，看下实现
<pre><code>
class MethodBeforeAdviceAdapter implements AdvisorAdapter, Serializable {

	@Override
	public boolean supportsAdvice(Advice advice) {
		return (advice instanceof MethodBeforeAdvice);
	}

	@Override
	public MethodInterceptor getInterceptor(Advisor advisor) {
                //获取advice
		MethodBeforeAdvice advice = (MethodBeforeAdvice) advisor.getAdvice();
                //把advice改造成MethodBeforeAdviceInterceptor拦截器
		return new MethodBeforeAdviceInterceptor(advice);
	}

}
</code></pre>
&emsp;&emsp;通过上面的例子，我们可以看到， MethodBeforeAdviceAdapter把Advisor适配成了MethodBeforeAdviceInterceptor。  
<h3 id="7">七、代理模式(Proxy) </h3>  
&emsp;&emsp;代理模式主要是利用代理对象对目标对象进行控制。可以分为静态代理（硬编码）和动态代理。我之前写过一篇[SpringAop源码分析](https://juejin.im/post/5bd7d53af265da0ab9161351)的文章，里面使用的JdkDynamicAopProxy和ObjenesisCglibAopProxy就是基于jdk和cglib的动态代理。  
<h3 id="8">八、组合模式(Composite) </h3>  
&emsp;&emsp;组合模式组合多个对象形成树形结构，用于描述“整体-部分”的关系。  
<h3 id="9">九、外观模式(Facade) </h3>  
&emsp;&emsp;定义一个高层次的接口对外服务，外部通过这个接口使用各个子系统中的一群接口。现在的智能家电管家就类似，一个开关键可以控制多个电器的开关。  
<h3 id="10">十、桥接模式(Bridge) </h3>  
todo ......  
<h3 id="11">十一、享元模式(Flyweight) </h3>  
todo ......    
<h3 id="12">十二、装饰模式(Decorator) </h3>  
&emsp;&emsp; 装饰模式：装饰类通过增加方法或者改变目标类接口的方式来增强或者改变原有类的功能。 这里和适配器的目的有些不一样，适配器是为了改造接口适应另外一种场景，不改变原有功能。  
<h3 id="13">十三、观察者模式(Observer) </h3>  
&emsp;&emsp;定义对象间的一对多的依赖关系，当一个对象的状态发生改变时，所有依赖于它的对象都得到通知并被自动更新。在spring中，事件的广播和监听就是这一模式的应用。详细可以看下[spring容器的启动](https://juejin.im/post/5bc987e1f265da0a867c6c34)当中第8步初始化广播器和第10步注册监听器，第10步中发布事件就是消息的通知。  
<h3 id="14">十四、策略模式(Strategy) </h3>  
&emsp;&emsp;由客户端决定（传入参数），决定使用何种策略（何种逻辑）来处理某种行为。比如旅行出行，你可以坐火车，也可以选择飞机。完全由人来决定使用什么策略。在spring中，我们实例化bean的时候，AbstractAutowireCapableBeanFactory.instantiateBean()方法中，如下  
<pre><code>
protected BeanWrapper instantiateBean(final String beanName, final RootBeanDefinition mbd) {
		try {
			Object beanInstance;
			final BeanFactory parent = this;
			if (System.getSecurityManager() != null) {
				beanInstance = AccessController.doPrivileged(new PrivilegedAction&lt;Object&gt;() {
					@Override
					public Object run() {
						return getInstantiationStrategy().instantiate(mbd, beanName, parent);
					}
				}, getAccessControlContext());
			}
			else {
                                //看getInstantiationStrategy()方法就是策略模式的实现
				beanInstance = getInstantiationStrategy().instantiate(mbd, beanName, parent);
			}
			BeanWrapper bw = new BeanWrapperImpl(beanInstance);
			initBeanWrapper(bw);
			return bw;
		}
		catch (Throwable ex) {
			throw new BeanCreationException(
					mbd.getResourceDescription(), beanName, "Instantiation of bean failed", ex);
		}
	}
</code></pre>  
&emsp;&emsp;我们可以看到，通过getInstantiationStrategy()方法来获取具体的实例化策略，这里本没有传入参数决定使用何种策略，因为这里默认只有一种策略，即使用CglibSubclassingInstantiationStrategy来创建bean实例。<br/>  
&emsp;&emsp;看到这里，大家可能会疑惑，这怎么和简单工厂模式这么像啊。。orz。。<br/>  
&emsp;&emsp;其实结构上两者真的非常像，但是用途上还是由区别的。<br/>  
&emsp;&emsp;1、简单工厂模式是创建型的，主要目的是为了创建对象；策略模式是行为型模式，主要是为了根据环境（条件），让一个对象在对中行为中选择一种行为。<br/>  
&emsp;&emsp;2、工厂相当于黑盒子，关注于工厂的创建；策略相当于白盒子，关注于行为的封装。<br/>  
<h3 id="15">十五、命令模式(Command) </h3>  
&emsp;&emsp;用户把请求封装成命令（对象），发送给接收者，然后由接收者执行具体的命令。这样做到了调用者和具体执行者的分离。  
<h3 id="16">十六、迭代器模式(Iterator) </h3>  
&emsp;&emsp;提供一种方法访问一个容器对象中各个元素，而又不需暴露该对象的内部细节。这个模式大家都不会陌生，java的各个集合类中就会有自己的迭代器实现。我也是模拟了ArrayList中迭代器的实现，来描述这个流程    
<h3 id="17">十七、模版方法模式(Template Method) </h3>  
&emsp;&emsp; 定义一个操作中的算法的骨架，而将一些步骤延迟到子类中。模板方法使得子类可以不改变一个算法的结构即可重定义该算法的某些特定步骤。  
&emsp;&emsp;在spring中，soring容器的启动过程，其实就是模版方法的实现。我们看下AbstractApplicationContext.refresh()方法。  
<pre><code>
@Override
	public void refresh() throws BeansException, IllegalStateException {
		synchronized (this.startupShutdownMonitor) {
			// Prepare this context for refreshing.
			prepareRefresh();

			// Tell the subclass to refresh the internal bean factory.
                        // 看这个创建beanFactory方法，里面就是由子类具体实现的。
                        // 里面的refreshBeanFactory()和getBeanFactory()都是抽象方法
			ConfigurableListableBeanFactory beanFactory = obtainFreshBeanFactory();

			// Prepare the bean factory for use in this context.
			prepareBeanFactory(beanFactory);

			try {
                                //钩子方法
				postProcessBeanFactory(beanFactory);

				// Invoke factory processors registered as beans in the context.
				invokeBeanFactoryPostProcessors(beanFactory);

				// Register bean processors that intercept bean creation.
				registerBeanPostProcessors(beanFactory);

				// Initialize message source for this context.
				initMessageSource();

				// Initialize event multicaster for this context.
				initApplicationEventMulticaster();

				// 钩子方法
				onRefresh();

				// Check for listener beans and register them.
				registerListeners();

				// Instantiate all remaining (non-lazy-init) singletons.
				finishBeanFactoryInitialization(beanFactory);

				// Last step: publish corresponding event.
				finishRefresh();
			}

			catch (BeansException ex) {
				if (logger.isWarnEnabled()) {
					logger.warn("Exception encountered during context initialization - " +
							"cancelling refresh attempt: " + ex);
				}

				// Destroy already created singletons to avoid dangling resources.
				destroyBeans();

				// Reset 'active' flag.
				cancelRefresh(ex);

				// Propagate exception to caller.
				throw ex;
			}

			finally {
				// Reset common introspection caches in Spring's core, since we
				// might not ever need metadata for singleton beans anymore...
				resetCommonCaches();
			}
		}
	}
</code></pre>  
&emsp;&emsp;我们可以看到refresh()方法定义了容器启动过程的步骤和顺序，其中postProcessBeanFactory(beanFactory)和onRefresh()是钩子方法，留给子类去增强。obtainFreshBeanFactory()这个方法中是可变步骤，refreshBeanFactory()和getBeanFactory()都是抽象方法，交由具体的子类去实现。这里只是简单介绍下，如果想了解spring容器详细一些的点，可以看下我之前写的一篇文章[spring容器的启动](https://juejin.im/post/5bc987e1f265da0a867c6c34)  

<h3 id="18">十八、解释器模式(Interpreter) </h3>  
todo...  
<h3 id="19">十九、访问者模式(Vistor)) </h3>  
todo...  
<h3 id="20">二十、备忘录模式(Memento) </h3>  
todo...  
<h3 id="21">二十一、中介者模式(Mediator) </h3>  
todo...  
<h3 id="22">二十二、责任链模式(Chain of Responsibility) </h3>  
todo...  
<h3 id="23">二十三、状态模式(State) </h3>  
todo... 


 
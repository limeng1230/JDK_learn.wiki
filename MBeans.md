# Means 简介

MBeans是JMX API里面最基础的一个概念，是一种管理bean,因此被称为MBeans.
一个MBean是一个被管理的Java对象，和普通的Java Bean类似，遵循JMX规范的设计模式。**一个MBean可以代表需要被管理的一个设备，程序，或者其他任何资源。**

MBeans暴露了一下管理接口：
1. 可读或者可写的属性集合。
2. 可被调用的操作。
3. 自我描述
这些管理接口在Mbeans的生命周期中一直被提供，mbeans可以通知预先定义的时间的发生。

JMX提供了以下五种类型的Mbeans。
1.  标准MBean
2. 动态MBean
3. 开放MBean
4. 实体MBean
5. MXBeans

# 标准MBean

https://docs.oracle.com/javase/tutorial/jmx/mbeans/standard.html
一个标准的MBean由一个MBean接口（SomethingMBean）和一个实现了该接口的类(Something)组成。接口中的每个方法都定义了一些需要暴露的属性或者操作。实现该接口的类需要提供具体的功能。

MBean接口中的方法有一些特殊的定义：标准的get和Set方法是被视为要暴露的可读或者可写的属性。其他类型的接口则是Operation操作。
实现MBean里面的方法可以很简单也可以很复杂。 一个Operation操作可以调用和触发其他类型的操作，可能会很复杂。一个attribute也可能随着resource的运行而改变。

一旦MBean被定义，他们代表的资源就可以被JMX管理。

JMX的一个核心点是MBean Server。MBean将自己注册到MBeanServer中。JMX中包含了一系列services去管理MBean.具体API信息可见https://docs.oracle.com/javase/8/docs/api/javax/management/MBeanServer.html

SomethingMBean ,Something, Main(MBeanServer, ObjectName, mbean ,register)
JConsole有点慢啊


BeanFactory与FactoryBean是spring中最重要的基础类，但是由于类名的原因，经常搞混，所以理清一下。



首先从API的角度看一下：

BeanFactory：

org.springframework.beans.factory.BeanFactory

The root interface for accessing a Spring bean Container. 

访问Spring Bean容器的根接口。

This is the basic client view of a bean container; 

further interfaces such as ListableBeanFactory andConfigurableBeanFactory are available for specific purposes.

它是Bean容器的基本客户端，进一步的借口有如ListableBeanFactory和ConfigurableBeanFactory 等用于特殊用途的借口。

This interface is implemented by objects that hold a number of bean definitions, each uniquely identified by a String name. 

此接有一口由持系列bean定义，由字符串唯一标识的对象实现。

Depending on the bean definition, the factory will return either an independent instance of a contained object (the Prototype design pattern), or a single shared instance (a superior alternative to the Singleton design pattern, in which the instance is a singleton in the scope of the factory).

根据bean定义，工厂将返回一个包含对象的任何一个独立的实例（原型设计模式），或一个单一的共享实例（更好的选择Singleton设计模式，其中的实例在范围的单工厂）。


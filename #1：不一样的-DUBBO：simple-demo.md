# 写一个简单的示例

## 准备工作

- 从tag 2.6.4 切一个分支出来；
- 瞄准 dubbo-demo
- 开搞

## 简单说明

原项目结构：

![原项目结构](./simple-demo/img-1.jpeg)

- 1、dubbo-demo-api 常规的 demo api定义，包内仅有一个 `com.alibaba.dubbo.demo.DemoService` 接口定义，方法有 `String sayHello(String name)`
- dubbo-demo-provider 实现了 `DemoService` ，以及 `META-INF/spring` 下的一个 provider.xml，最后一个文件是 Provider.java 启动类
- dubbo-demo-consumer 仅有一个 Consumer.java 的启动类和任然在`META-INF/spring` 下的一个 consumer.xml

- [ ] 占坑，这个地方会放一张修改完之后的一个截图

## 运行一下

大家首先一起来看看原始的运行效果，这个地方注意要增加一个参数（或者采用 debug 的方式运行）：在 `Run/Debug Configuration -> VM options` 写入以下参数 `-Djava.net.preferIPv4Stack=true`，原因在 demo 中的注释中已经完全说明，请查收？！

![运行情况](./simple-demo/img-3.jpeg)

## 找茬xml

其实也没啥找茬的，我就是想去掉 xml 而已就这么简单。那首先来看看 provider 的 xml 配置有哪些东西吧。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:dubbo="http://dubbo.apache.org/schema/dubbo"
       xmlns="http://www.springframework.org/schema/beans"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-4.3.xsd
       http://dubbo.apache.org/schema/dubbo http://dubbo.apache.org/schema/dubbo/dubbo.xsd">

    <dubbo:application name="demo-provider"/>

    <dubbo:registry address="multicast://224.5.6.7:1234"/>

    <dubbo:protocol name="dubbo" port="20880"/>

    <bean id="demoService" class="com.alibaba.dubbo.demo.provider.DemoServiceImpl"/>

    <dubbo:service interface="com.alibaba.dubbo.demo.DemoService" ref="demoService"/>

</beans>
```

- 配置了 application 标签，name 属性；
- registry 标签，address 为组播地址224.5.6.7，端口为1234，**注册地址**。【此处不深入的聊组播协议，我就简单的给大家举个栗子：这个 ip 地址（224.0.0.0 - 239.255.255.255）呢是固定范围的，ip+端口，此处表示注册/订阅（provider/consumer）中心。】
- protocol：默认协议，协议端口号是20880
- 定义了一个 spring 的 bean 对象`demoService`
- service：将`demoService`作为一个服务暴露提供出去

接着是 consumer 的 xml 配置项:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:dubbo="http://dubbo.apache.org/schema/dubbo"
       xmlns="http://www.springframework.org/schema/beans"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-4.3.xsd
       http://dubbo.apache.org/schema/dubbo http://dubbo.apache.org/schema/dubbo/dubbo.xsd">

    <dubbo:application name="demo-consumer"/>

    <dubbo:registry address="multicast://224.5.6.7:1234"/>

    <dubbo:reference id="demoService" check="false" interface="com.alibaba.dubbo.demo.DemoService"/>

</beans>
```

- 配置了 application 标签，name 属性；
- registry 标签，address 为组播地址224.5.6.7，端口为1234，**注册地址**。大家约定的交货地点，货带了吗？！！
- reference 标签：服务消费者引用配置项，主要属性有 id 和 interface，就是 api 包对应的接口实现配置。【挖个坑：consumer 这玩意儿就这样就可以用了？是不是没 spring 啥事儿啊？您别急，后边慢慢来】

对应的 xml 标签的配置项有很多，大家可以参照官网说明：[schema 配置参考手册](http://dubbo.apache.org/zh-cn/docs/user/references/xml/introduction.html)，其间也有相应的 xml 配置到注解配置或者 API 配置的相应转换关系。

## how to change

那我们就来开始去 xml 吧！

- 换 `ApplicationContext`: 既然要去掉 xml，那自然也不需要在用`ClassPathXmlApplicationContext`来加载 xml 了；咱也不卖关子，直接说：找 `AbstractApplicationContext` 的继承类看看，看一下 spring 的实现，对应有以下若干个实现：

![AbstractApplicationContext 子类](./simple-demo/img-4.png)

- 三个抽象类就直接略过
- 其次咱不是 web 项目，不需要提供 webContext，得 web 相关的几个类去掉了
- xml 相关的几个去掉了
- 那么就还剩下：
  - AnnotationConfigApplicationContext: 可以使用注解的形式，scan 扫描包等的操作来进行 spring 的类注册；
  - BusApplicationContext：这玩意儿仔细看，并不是 spring 的实现，他是 Apache CXF 的实现，是为了整合 spring 到 CXF提供的，显然这儿我们也不需要那么强大的一个 Services 框架来仅仅是管理 context 的；
  - GenericApplicationContext：其实这个也需要使用 xml 的，为什么单独取出来呢，是想让大家也去看看对应的注释，了解一下为什么会有那么多的 xml 的 context 实现，为什么说其他的更灵活，这些不在本次的探讨范围
  - GenericGroovyApplicationContext：GenericApplicationContext 的子类，实现的是基于 groovy 配置的方式来加载配置；
  - ResourceAdapterApplicationContext：这个是给 JCA（Java Connector Architecture）写的实现，讲真这个玩意儿我真不知道怎么用，也就不装逼了 ^.^///
  - StaticApplicationContext：仅支持b编程方式来注册 bean,官方建议测试的时候使用。

所以在此选中：AnnotationConfigApplicationContext

```Java
//ClassPathXmlApplicationContext context = new ClassPathXmlApplicationContext(new String[]{"META-INF/spring/dubbo-demo-provider.xml"});
AnnotationConfigApplicationContext context = new AnnotationConfigApplicationContext();
context.refresh();
```

接着怎么将 dubbo 的这些标签也替换掉呢？

在此我将这一系列的 dubbo 配置都使用一个 `ProviderConfiguration` 类来代替实现，此处我将采用 Java 的方式来进行配置：

```Java
// ProviderConfiguration.java
package com.alibaba.dubbo.demo.provider;

import com.alibaba.dubbo.config.ApplicationConfig;
import com.alibaba.dubbo.config.ProtocolConfig;
import com.alibaba.dubbo.config.RegistryConfig;
import com.alibaba.dubbo.config.spring.context.annotation.DubboComponentScan;
import org.springframework.context.annotation.Bean;

@DubboComponentScan(basePackages = "com.alibaba.dubbo.demo.provider")
public class ProviderConfiguration {

    /**
     * {@see http://dubbo.apache.org/zh-cn/docs/user/references/xml/dubbo-application.html}
     */
    @Bean("dubbo-annotation-provider")
    public ApplicationConfig applicationConfig() {
        ApplicationConfig applicationConfig = new ApplicationConfig();
        applicationConfig.setName("demo-provider");
        return applicationConfig;
    }

    /**
     * {@see http://dubbo.apache.org/zh-cn/docs/user/references/xml/dubbo-registry.html}
     */
    @Bean("my-registry")
    public RegistryConfig registryConfig() {
        RegistryConfig registryConfig = new RegistryConfig();
        registryConfig.setAddress("multicast://224.5.6.7:1234");
        return registryConfig;
    }

    /**
     * {@see http://dubbo.apache.org/zh-cn/docs/user/references/xml/dubbo-protocol.html}
     */
    @Bean("dubbo") // 需要加上 name,因为默认的协议需要根据这个 name 进行获取
    public ProtocolConfig protocolConfig() {
        ProtocolConfig protocolConfig = new ProtocolConfig();
        protocolConfig.setName("dubbo");
        protocolConfig.setPort(20880);
        return protocolConfig;
    }

}
```

更多的对应关系，请查看: [schema 配置参考手册](http://dubbo.apache.org/zh-cn/docs/user/references/xml/introduction.html)

调整之后的 `Provider.java`

```Java
package com.alibaba.dubbo.demo.provider;

import org.springframework.context.annotation.AnnotationConfigApplicationContext;

public class Provider {

    public static void main(String[] args) throws Exception {
        //Prevent to get IPV6 address,this way only work in debug mode
        //But you can pass use -Djava.net.preferIPv4Stack=true,then it work well whether in debug mode or not
        System.setProperty("java.net.preferIPv4Stack", "true");
        //ClassPathXmlApplicationContext context = new ClassPathXmlApplicationContext(new String[]{"META-INF/spring/dubbo-demo-provider.xml"});
        AnnotationConfigApplicationContext context = new AnnotationConfigApplicationContext();
        context.register(ProviderConfiguration.class);
        context.refresh();
        context.start();

        System.in.read(); // press any key to exit
    }

}
```

最后需要将`DemoServiceImpl`作为服务提供出去，也就是去替代 `service` 标签

```Java
package com.alibaba.dubbo.demo.provider;

import com.alibaba.dubbo.config.annotation.Service;
import com.alibaba.dubbo.demo.DemoService;
import com.alibaba.dubbo.rpc.RpcContext;
import java.text.SimpleDateFormat;
import java.util.Date;

// 关注这个注解，不是 spring 的注解
@Service
public class DemoServiceImpl implements DemoService {

    @Override
    public String sayHello(String name) {
        System.out.println("[" + new SimpleDateFormat("HH:mm:ss").format(new Date()) + "] Hello " + name + ", request from consumer: " + RpcContext.getContext().getRemoteAddress());
        return "Hello " + name + ", response from provider: " + RpcContext.getContext().getLocalAddress();
    }

}
```

在这儿测试一下，debug 断点启动一下 Provider，增加一个`New Watch` : `((DemoService) context.getBean("demoServiceImpl")).sayHello("wahahaha")`
证明这个类确实是被注册到了 Spring 容器中，但是我们并没有声明 spring 的 `baseScanPackage`，那么这儿怎么将这个类给放入到容器中的呢？这个是今天挖的第二个坑。

第一阶段 Provider 改造大体结束了，接下来进行简单的测试，consumer 没有改变的情况下的运行情况如下：

![第一阶段改造后的运行情况](./simple-demo/img-5.png)

接下来是第二阶段的改造：改造 consumer；相应的也有去 xml，找替代 Java API 等方式来做，修改的文件内容如下：

```Java
// Consumer.java
package com.alibaba.dubbo.demo.consumer;

import org.springframework.context.annotation.AnnotationConfigApplicationContext;

public class Consumer {

    public static void main(String[] args) {
        //Prevent to get IPV6 address,this way only work in debug mode
        //But you can pass use -Djava.net.preferIPv4Stack=true,then it work well whether in debug mode or not
        System.setProperty("java.net.preferIPv4Stack", "true");
        AnnotationConfigApplicationContext context = new AnnotationConfigApplicationContext();
        context.register(ConsumerConfiguration.class);
        context.refresh();
        context.start();
        ConsumerConfiguration configuration = (ConsumerConfiguration) context.getBean("consumerConfiguration"); // get remote service proxy

        while (true) {
            try {
                Thread.sleep(1000);
                String hello = configuration.demoService.sayHello("world"); // call remote method
                System.out.println(hello); // get result

            } catch (Throwable throwable) {
                throwable.printStackTrace();
            }


        }

    }
}

// ConsumerConfiguration.java
package com.alibaba.dubbo.demo.consumer;

import com.alibaba.dubbo.config.ApplicationConfig;
import com.alibaba.dubbo.config.RegistryConfig;
import com.alibaba.dubbo.config.annotation.Reference;
import com.alibaba.dubbo.config.spring.context.annotation.DubboComponentScan;
import com.alibaba.dubbo.demo.DemoService;
import org.springframework.context.annotation.Bean;

@DubboComponentScan("com.alibaba.dubbo.demo.consumer")
public class ConsumerConfiguration {

    @Bean("dubbo-annotation-consumer")
    public ApplicationConfig applicationConfig() {
        ApplicationConfig applicationConfig = new ApplicationConfig();
        applicationConfig.setName("dubbo-consumer");
        return applicationConfig;
    }

    @Bean
    public RegistryConfig registryConfig() {
        RegistryConfig registryConfig = new RegistryConfig();
        registryConfig.setAddress("N/A");
        return registryConfig;
    }

    @Reference(registry = "multicast://224.5.6.7:1234", url = "dubbo://127.0.0.1:20880")
    public DemoService demoService;

}
```

在这个环节中，注意几个地方：

- ConsumerConfiguration.java 中我没有设置 `RegistryConfig` 的注册中心信息，而是改在了使用 reference 注解中的属性配置。
- Reference 注解中的 `registry` 和 `url` 分别表示的是什么信息？
- 使用 debug 模式启动的时候，试着去查找一下 `DemoService` 这个类（或其类似的代理类）是否注入到相应的 Spring 容器中。

## 预结束环节

因为还有后半截的准备，本次内容就只讲怎么去替换。下期内容会继续探讨：

- dubbo 是不是可以去掉  spring 的依赖单独运行。这也是本次挖的第一个坑
- dubbo 中的 register、subscribe、invoke、notify
- 简单探讨一下 spring 的启动，spring 的各大组件

see you next time!
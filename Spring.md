* 首先创建一个maven项目 
* 在pom.xml文件中注入依赖，在官网[Link](https://mvnrepository.com/)中搜索Spring Context，然后复制配置代码，在pom.xml文件中创建<dependencies></dependencies>,将刚刚复制的内容放在该标签中，然后在resources中创建spring config的xml文件，在创建<bean></bean>标签
```xml
<bean class="#需要配置的class#" id="name">
    <description>用于描述bean是用来干什么的</description>
</bean>

<!--设置bean的别名-->
<alias name="user" alias="nathan"></alias>
```
* 测试在Test.java下新建测试类，“alt+enter”add "JUnit" to classpath 
```java
@Test
public void Test(){
    //ApplicationContext负责实例化、配置和组装Bean
    //spring的底层核心接口
    //加载spring容器
    //ClassPathXmlApplicationContext根据项目路径的xml来实例化spring
    //FilePathXMLApplicationContext根据磁盘路径的xml来实例化spring
    //在容器实例化的时候就会加载所有的bean
    ApplicationContext ioc = new ClassPathXmlApplicationContext("spring.ioc.xml");//User user = new User();
    //获取bean
    //通过类名来获取bean    getBean(User.class)；
    //通过bean的名字或者id来获取bean    getBean("user");//但是因为根据名字user无法确定其类型，所以需要强制转换一下    (User)ioc.getBean("user");
    //通过类名加名字来获取bean    getBean("user", User.class);
    User bean = ioc.getBean(User.class);
    System.out.println(bean);
}
```
* 基于setter方法的依赖注入
```xml
<!--依赖注入begin-->
<!--基于setter方法的依赖注入-->
<bean class="cn.nathan.beans.User" id="user2">
    <!--property中name的值对应的是setter方法的名字-->
    <!--如setter方法名字为setIdxx，那么property就会变成name="idxx" -->
    <property name="id" value="100"></property>
    <property name="user" value="nathan"></property>
    <property name="userName" value="nathanGu"></property>
</bean>

<!--基于构造函数的依赖注入-->
<!--基于name属性设置构造函数参数-->
<!--也可以基于index属性设置，这取决于构造函数中参数的下标，从0开始-->
<bean class="cn.nathan.beans.User" id="user3">
    <constructor-arg name="id" value="200"></constructor-arg>
    <constructor-arg name="user" value="nathan1"></constructor-arg>
    <constructor-arg name="userName" value="nathanGu1"></constructor-arg>
</bean>
<!--依赖注入end-->
```
* 基于setter方法引用外部bean的依赖注入
```xml
<bean class="cn.nathan.beans.User" id="user4">
    <property name="id" value="300"></property>
    <property name="userName" value="nathanGu2"></property>
    <property name="user" value="nathan2"></property>
    <property name="aClass" ref="aClass"></property>
</bean>


<bean class="cn.nathan.beans.Class" id="aClass">
    <property name="classNum" value="Class_A"></property>
</bean>
```
* 基于setter方法的内部bean依赖注入
```xml
<bean class="cn.nathan.beans.User" id="user5">
    <property name="id" value="400"></property>
    <property name="user" value="nathan3"></property>
    <property name="userName" value="nathanGu3"></property>
    <property name="aClass">
        <bean class="cn.nathan.beans.Class">
            <property name="classNum" value="Class_B"></property>
        </bean>
    </property>
</bean>  
<!--list注入：如果泛型是基本数据类型就是用value标签，如果是对象就是用bean标签-->
```

* 使用p命名空间来简化基于setter方法的依赖注入，同理使用c命名空间是基于constructor的
```xml
<bean class="cn.nathan.beans.User" id="user7" p:id="600" p:user="nathan5" p:userName="nathanGu5"></bean>
<!--p命名空间不支持集合List-->
```
* 自动注入
```xml
<!--自动注入
    - byType： 根据类型自动匹配，但是如果同时有多个相同Type的Bean则会报错，如Class类有aClass1，aClass2，则会报错
    - byName: 根据set方法名字来匹配，如Class类的set方法为setClassNum()，那么在有aClass，aClass2的情况下会自动匹配aClass
    - constructor: 根据构造器去匹配，优先根据名字去匹配,如果没有匹配到那么再根据set方法名字匹配，最后才根据type匹配
                   如果constructor中有多个参数，那么ioc容器中也必须提供相应个数的参数，否则一个参数都没办法注入：public Person(A a1, B b1)
                   那么将A和B注入到Person中，必须要提供A和B的bean
    -->
    <bean class="cn.nathan.beans.User" id="user9" autowire="constructor"></bean>
    <bean class="cn.nathan.beans.Class" id="aClass1">
        <property name="classNum" value="Class_C"></property>
    </bean>
    <bean class="cn.nathan.beans.Class" id="aClass2">
        <property name="classNum" value="Class_C"></property>
    </bean>
```
```java
//根据constructor注入，新加一个只带有待注入参数的有参构造函数
public User(Class aClass1) {
        this.aClass = aClass1;
    }
//那么bean就会根据constructor的名字去匹配，如果同时出现id为aClass1和aClass2的bean，那么会匹配到aClass1
```

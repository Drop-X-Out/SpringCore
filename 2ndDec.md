spring.xml :

<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="
        http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

<!-- bean definitions here -->
    <bean id="programmer" class="com.java.Programmer" scope="prototype">
    <property name="age" value="21"></property>
<!--        <constructor-arg name="lap" ref="lap1" />-->
<!--        <constructor-arg name="age" value="21" />-->
        <property name="com" ref="lap1" />
    </bean>
    <bean id="programmer2" class="com.java.Programmer">

    </bean>
    <bean id="lap1" class="com.java.Laptop">

    </bean>


</beans>



app.java

package com.java;

import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

/**
 * Hello world!
 *
 */
public class App 
{
    public static void main( String[] args )
    {
        ApplicationContext context = new ClassPathXmlApplicationContext("spring.xml");
        Programmer obj1 =(Programmer)context.getBean("programmer");
//        obj1.setAge(21);
        System.out.println(obj1.getAge());
        obj1.code();
//
//        Programmer obj2 =(Programmer)context.getBean("programmer");
//        System.out.println(obj2.age);
    }
}

//JVM -> IoC Container -> obj,obj2


Laptop.java

package com.java;

public class Laptop implements Computer {
//    public Laptop(){
//        System.out.println("Laptop Object Created");
//    }
    @Override
    public void compile(){
        System.out.println("Compiling using Laptop..");
    }
}


desktop.java

package com.java;

public class Desktop implements Computer{
    @Override
    public void compile(){
        System.out.println("Compiling using Desktop..");
    }
}


programmer.java

package com.java;

import java.beans.ConstructorProperties;

public class Programmer {

    private int age;
    private Computer com;



//    public Laptop getLap() {
//        return lap;
//    }
//
//    public void setLap(Laptop lap) {
//        this.lap = lap;
//    }

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        System.out.println("Setter called");
        this.age = age;
    }

    public Programmer(){

        System.out.println("Object Created");
    }

//    @ConstructorProperties({"age","lap"})
//    public Programmer(int age,Laptop lap){
//        System.out.println("Constructor Called");
//         this.age = age;
//         this.lap = lap;
//    }


    public Computer getCom() {
        return com;
    }

    public void setCom(Computer com) {
        this.com = com;
    }

    public void code(){

        com.compile();
    }
}



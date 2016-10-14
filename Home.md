1.Because autowiring by type may lead to multiple candidates, it is often necessary to have more control over the selection process. One way to accomplish this is with Spring's @Qualifier annotation. You can associate qualifier values with specific arguments, narrowing the set of type matches so that a specific bean is chosen for each argument. Here are some the problems.

class Instrument:
public interface Instrument {
    public void play();
}
class Guitar:
public class Guitar implements Instrument {
    public void play() {
        System.out.println("guitar guitar");
    }
}
class Saxophone:
public class Saxophone implements Instrument {
    public void play() {
        System.out.println("saxophone saxophone");
    }
}
class Performer:
public interface Performer {
    public void perform();
}
class Instrumentalsit:
public class Instrumentalist implements Performer{
    private Instrument instrument;
    //setter/getter method
    public void perform() {
        instrument.play();
    }
}
class Application:
public class Application {
    public static void main(String[] args) {
        ApplicationContext context = new ClassPathXmlApplicationContext("Beans.xml");
        Performer Jenny = context.getBean(Instrumentalist.class());
        Jenny.perform();
    }
}
Beans.xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:p="http://www.springframework.org/schema/p"
    xmlns:util="http://www.springframework.org/schema/util"
    xmlns:context="http://www.springframework.org/schema/context"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd
        http://www.springframework.org/schema/util http://www.springframework.org/schema/util/spring-util-3.0.xsd
        http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd"
        **default-autowire='byType'**>
    <!--<context:annotation-config/>-->
	<bean id='guitar' class='Guitar' />
	<bean id='saxophone' class='Saxophone' />
	<bean id='Jenny' class='Instrumentalist' />
</beans>
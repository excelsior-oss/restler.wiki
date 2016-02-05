# Restler Quick Start
## What is it?
*Restler* is a library that automatically generates proxies to access Spring beans annotated with *Spring MVC* annotations such as `@Controller` and `@RestController` over HTTP. *Restler* helps you avoid boilerplate code in your clients for *Spring MVC*-based REST services.

Please follow the steps below to integrate *Restler* into your project:
 * Make sure that the client has access to the classes and/or interfaces annotated with *Spring MVC* annotations including all their parameters and exceptions;
 * Add *Restler* to your client project dependencies;
 * Create an instance of class `org.restler.Service`.

Once this is done, you will be able to create objects that implement interfaces of your controllers by executing the respective HTTP requests.

## Adding controller classes to client's CLASSPATH
One of our primary target is to develop *Restler* as transparent as possible, and  minimize the requirements imposed on your code. However, there is one requirement that cannot be avoided: controller classes you would like to access over HTTP should be available to the clients. 

Why is that necessary?
 * Firstly, *Restler* needs some type (class or interface) to generate an implementation and provide it to you;
 * Secondly, *Restler* needs information about mappings of URLs to your controllers. The best way is to read mappings directly from your controller annotations.

As the dependency between client and server implementations is an example of poor design, *Restler* supports inversion of that dependency. Please visit [TODO: dedicated article](http://todo.com) to find out more information on the subject.

## Adding Restler to project dependencies
*Restler* releases are published on *Maven Central*. In order to add *Restler* into dependencies, please copy the snippet corresponding to your build system from the [*Restler* page](https://maven-badges.herokuapp.com/maven-central/org.restler/restler-spring-mvc) at Maven Central.

## org.restler.Service class instantiation
The best way to create an instance of the `Service` class is by using the `Restler` class. In the simplest case, the builder is configured with just the server URL and support of Spring MVC:
```java
  Service service = new Restler("http://localhost:8080", new SpringMvcSupport()).build(); // create service
  UserController userControllerProxy = service.produceClient(UserController.class); // create remote REST controller proxy
  userControllerProxy.login(login, pass); // execute a REST request
```

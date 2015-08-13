# Restler Quick Start
## What is it?
*Restler* is a library that automatically generates proxies to access Spring beans annotated with *Spring MVC* annotations such as `@Controller` and `@RestController` over HTTP. *Restler* helps you avoid boilerplate code in your clients based on *Spring MVC* REST services.

Please follow the steps below to integrate *Restler* into your project:
 * Make sure that the client has access to the classes or interfaces annotated with *Spring MVC* annotations including all their parameters and exceptions;
 * Add *Restler* to your project dependencies;
 * Create an instance of class `org.restler.Service`.

Once this is done, you will be able to create objects that implement interfaces of your controllers with corresponding HTTP calls execution.

## Adding controller classes to client's CLASSPATH
One of our primary targets was to develop *Restler* as transparent as possible, and  minimize the requirements imposed on your code. However, there is one requirement that cannot be avoided: controller classes you would like to access over HTTP should be available for the clients. 

Why is it necessary?
 * Firstly, we need some type (class or interface) to generate the implementation and provide it to you;
 * Secondly, we need to retrieve the URLs mappings information to your controllers. The best way is to read mappings directly from your controller annotations.

As the dependency between client and server implementations is an example of a poor design, *Restler* supports inversion of that dependency. Please visit [TODO: dedicated article](http://todo.com) to find out more information on the subject.

## Adding Restler to project dependencies
*Restler* releases are published on *Maven Central*. In order to add *Restler* into dependencies, please copy the snippet corresponding to your build system from *Restler* page at [Maven Central](http://search.maven.org/#artifactdetails%7Corg.restler%7Crestler-core%7C0.1.1%7Cjar).

## org.restler.Service class instantiation
The best way to create the instance of Service class is to use `ServiceBuilder` class. In the simplest case, builder may be configured with the help of the server URL:
``java
  Service service = new ServiceBuilder("http://localhost:8080").build(); // create service
  UserController userControllerProxy = service.produceClient(UserController.class); // create  remote REST controller proxy
  userControllerProxy.login(login, pass); // execute REST request
```

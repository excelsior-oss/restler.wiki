# Restler ToDo
In this tutorial we are going to develop a simple server for todo list management and console client for it using *Restler*.

## Architecture
The application consists of 3 parts: API, server and client. The server will implement API, and the client will depend on it.

![Restler ToDo Architecture](https://cloud.githubusercontent.com/assets/1336130/9005632/26b1bbdc-3799-11e5-8b4c-aacee3ababf6.png)

*Restler Todo Architecture*

![Restler ToDo Project Structure](https://cloud.githubusercontent.com/assets/1336130/9005644/432ad76c-3799-11e5-8325-dff587a964f0.png)

*Restler Todo Project Structure*

Let's consider each of the following parts in detail.

### Build
The root build file contains only the subprojects section that adds *java* plugin, maven repositories and set the source and the target versions to Java 1.8.
```gradle
subprojects {

	apply plugin: 'java'

	repositories {
    	mavenCentral()
    	maven { url "http://repo.maven.apache.org/maven2" }
	}

	sourceCompatibility = 1.8
	targetCompatibility = 1.8
}
```
## API
### Code
The API consists of two classes: `Todo` and `Todos`. `Todo` is a simple DTO that is transfered between the client and the server, `Todos` describes the operations provided by the server.
```java
public class Todo implements Serializable {

	public final String id;
	public final String name;
	public final String description;
	public final boolean done;

	@JsonCreator
	public Todo(@JsonProperty("id") String id,
            	@JsonProperty("name") String name,
            	@JsonProperty("description") String description,
            	@JsonProperty("done") boolean done) {
    	this.id = id;
    	this.name = name;
    	this.description = description;
    	this.done = done;
	}

	public Todo(String name, String description, boolean done) {
    	this(null, name, description, done);
	}

	public Todo withId(String id) {
    	return new Todo(id, name, description, done);
	}

	@Override
	public String toString() {
    	return "Todo{" +
            	"id='" + id + '\'' +
            	", name='" + name + '\'' +
            	", description='" + description + '\'' +
            	", done=" + done +
            	'}';
	}

}
```

`Todo` class doesn't stand out in any way, except that it's immutable, and getters are dropped out in favor of public fields because any logic requiring getter may be placed in the constructor.

Constructor parameter names duplication in annotations may be avoided with the help of *Jackson Paranamer* module, but it is [not supported yet](https://github.com/excelsior-oss/restler/issues/36)

```java
@RestController("todo")
public interface Todos {

	@RequestMapping(value = "", method = RequestMethod.POST)
	Todo create(@RequestBody Todo todo);

	@RequestMapping(value = "/{id}", method = RequestMethod.PUT)
	Todo update(@PathVariable String id, @RequestBody Todo todo);

	@RequestMapping(value = "/{id}", method = RequestMethod.DELETE)
	Todo delete(@PathVariable String id);

	@RequestMapping(value = "/{id}", method = RequestMethod.GET)
	Todo get(@PathVariable String id);

	@RequestMapping(value = "", method = RequestMethod.GET)
	Todo[] list();

}
```

`Todos` is an interface that will be implemented into the server module. But that class does not specify Java interface only, but also REST interface. Specifically, it describes which HTTP request may be executed on Todo resource. For *Restler* that solution is of particular importance because the client doesn’t depend on the server implementation, it depends only on its interface.

But, as everything in the software world, that solution has a flaw:  interface method parameters are not writen in Java class files by default. That parameter names can’t be retrieved in runtime. There are two ways to avoid that limitation:
  1. Define parameter names in the annotation (i.e. `@PathVariable("id")`)
  2. Add javac `"-parameters"` flag to enforce the writiting of the interface parametes into the class-files.

In this tutorial we chose the second way.

### Build
In API's build-file required dependencies and flag `-parameters` (see **Code** section) are added.
```gradle
dependencies {
	compile 'org.springframework:spring-webmvc:4.1.7.RELEASE',
        	'com.fasterxml.jackson.core:jackson-databind:2.5.4'
}

  compileJava {
	options.compilerArgs << '-parameters'
}
```

## Server
### Code
The server will be based on *Spring Boot*, so it will be defined  only in two classes:
```java
@SpringBootApplication
@Configuration
@EnableWebMvc
public class Starter {

	@Bean Todos todos() {
    	return new TodosController();
	}

	public static void main(String[] args) {
    	SpringApplication.run(Starter.class, args);
	}

}
```
```java
public class TodosController implements Todos {

	private ConcurrentHashMap<String, Todo> todos = new ConcurrentHashMap<>();

	@Override
	public Todo create(Todo todo) {
    	String id = UUID.randomUUID().toString();
    	Todo storedTodo = todo.withId(id);
    	todos.put(id, storedTodo);
    	return storedTodo;
	}

	@Override
	public Todo update(String id, Todo todo) {
    	return todos.put(id, todo.withId(id));
	}

	@Override
	public Todo delete(String id) {
    	return todos.remove(id);
	}

	@Override
	public Todo get(String id) {
    	return todos.get(id);
	}

	@Override
	public Todo[] list() {
    	return todos.values().toArray(new Todo[todos.size()]);
	}
}
```

`Starter` class is the configuration and the server entry point at the same time. `TodosController` is a trivial server implementaion that uses in-memory map to store todos.

### Build
Required dependencies are specified In the server build file and *application* plugin is applied, so that the server can be packed and run as an application.
```gradle

apply plugin: 'application'

mainClassName = 'org.restler.todo.Starter'

dependencies {
	compile project(':api'),
        	'org.springframework.boot:spring-boot-starter-web:1.2.5.RELEASE'
}
```

## Client
### Code

The client is introduced only in one class:
```java
public class TodoClient {

	private HashMap<String, Function<String[], Result>> handlers;
	private Todos todos;

	public TodoClient() {
    	handlers = new HashMap<>();
    	handlers.put("e", this::exitHandler);
    	handlers.put("l", this::listHandler);
    	handlers.put("c", this::createHandler);
    	handlers.put("u", this::updateHandler);
    	handlers.put("d", this::deleteHandler);
    	handlers.put("g", this::getHandler);
	}

	public static void main(String[] args) throws IOException {
    	new TodoClient().run();
	}

	private void run() throws IOException {
    	ServiceBuilder builder = new ServiceBuilder("http://localhost:8080");
    	Service todosService = builder.build();
    	todos = todosService.produceClient(Todos.class);

    	try (BufferedReader reader = new BufferedReader(new InputStreamReader(System.in))) {
        	reader.lines().
                	map(command -> {
                    	String[] cmdParts = command.split(" ");
                    	return handlers.getOrDefault(cmdParts[0], this::defaultHandler).apply(tail(cmdParts));
                	}).
                	filter(Result.BREAK::equals).findAny();
    	}
	}

	private Result createHandler(String[] args) {
    	todos.create(todo(args));
    	return Result.CONTINUE;
	}

	private Result updateHandler(String[] args) {
    	todos.update(args[0], todo(tail(args)));
    	return Result.CONTINUE;
	}

	private Result deleteHandler(String[] args) {
    	todos.delete(args[0]);
    	return Result.CONTINUE;
	}

	private Result listHandler(String[] args) {
    	Arrays.stream(todos.list()).
            	map(todo -> todo.id).
            	forEach(System.out::println);
    	return Result.CONTINUE;
	}

	private Result getHandler(String[] args) {
    	System.out.println(todos.get(args[0]));
    	return Result.CONTINUE;
	}

	private Result exitHandler(String[] args) {
    	return Result.BREAK;
	}

	private Result defaultHandler(String[] args) {
    	return Result.CONTINUE;
	}

	private Todo todo(String[] args) {
    	return new Todo(args[0], args[1], Boolean.valueOf(args[2]));
	}

	private String[] tail(String[] cmdParts) {
    	return Arrays.copyOfRange(cmdParts, 1, cmdParts.length);
	}

	private enum Result {CONTINUE, BREAK}
}
```

Only 3 lines are of interest for us:
```java
ServiceBuilder builder = new ServiceBuilder("http://localhost:8080");
Service todosService = builder.build();
todos = todosService.produceClient(Todos.class);
```

In these lines we create instance of class that implements `Todos` interface that we will use later to perform todos list operations.

### Build
In the client build file required dependencies are specified and *application* plugin is applied, so thet the server can be packed and run as application.
```gradle
apply plugin: 'application'

mainClassName = 'org.restler.todo.client.TodoClient'

dependencies {
	compile 'org.restler:restler-core:0.2.0',
        	project(':api')
}
```

## Run the app
At first we need to build the project:
```bash
./gradlew build
```

Then we need to start the server:
```bash
./gradlew :server:run
```

Running of the client is a little bit complicated because when *Gradle* starts application there is no console presented, and we should run it manually. But thanks to *application* plugin we only need to unzip the created archive and run a script:
```bash
unzip client/build/distributions/client-0.1.0-SNAPSHOT.zip
client-0.1.0-SNAPSHOT/bin/client
```

## Manual implementation of Todos interface
Without *Restler* we need to implement `Todos` interface manually with the following class:

```java

package org.restler.todo.client;

import org.restler.todo.Todo;
import org.restler.todo.Todos;
import org.springframework.http.HttpMethod;
import org.springframework.http.RequestEntity;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.client.RestTemplate;

import java.net.URI;
import java.net.URISyntaxException;

public class ManualTodosImpl implements Todos {

	private static final String baseUrl = "http://localhost:8080/";
	private RestTemplate restTemplate = new RestTemplate();

	@Override
	public Todo create(Todo todo) {
    	return restTemplate.postForObject(baseUrl, todo, Todo.class);
	}

	@Override
	public Todo update(String id, @RequestBody Todo todo) {
    	try {
        	return restTemplate.exchange(new RequestEntity<>(todo, null, HttpMethod.PUT, new URI(baseUrl + "/" + id)), Todo.class).getBody();
    	} catch (URISyntaxException e) {
        	throw new RuntimeException("Unexpected exception", e);
    	}
	}

	@Override
	public Todo delete(@PathVariable String id) {
    	try {
        	return restTemplate.exchange(new RequestEntity<>(null, null, HttpMethod.DELETE, new URI(baseUrl + "/" + id)), Todo.class).getBody();
    	} catch (URISyntaxException e) {
        	throw new RuntimeException("Unexpected exception", e);
    	}
	}

	@Override
	public Todo get(@PathVariable String id) {
    	return restTemplate.getForObject(baseUrl + "/" + id, Todo.class);
	}

	@Override
	public Todo[] list() {
    	return restTemplate.getForObject(baseUrl, Todo[].class);
	}

}
```
# Restler ToDo 
In this tutorial we will develop simple server for todo list management and consle client for it using Restler.

## Architecture 
The application will consist of 3 parts: API, server and client. The server will implement API, but client will depend on it.

![Restler ToDo Architecture](https://cloud.githubusercontent.com/assets/1336130/9005632/26b1bbdc-3799-11e5-8b4c-aacee3ababf6.png)

*Restler Todo Architecture*

![Restler ToDo Project Structure](https://cloud.githubusercontent.com/assets/1336130/9005644/432ad76c-3799-11e5-8325-dff587a964f0.png)

*Restler Todo Project Structure*

Let's look at each part in details.

### Build
The root build-fill conatain only subprojects section, that adds *java* plugin, maven-repositories and sets source and target version to java 1.8.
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
The API consist of two classes - Todo and Todos. Todo is simple DTO, that transfers between client and server and Todos describes the operations provided by server.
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

There is nothing interesting with Todo class, except that it's immutable and getters are dropped out in favor of public fields, because any logic that may require getter may be placed at constructor.

Constructor parameters name dublication in annotations may be avoided with help of Jackson Paranamer module, but it's [not supported yet](https://github.com/excelsior-oss/restler/issues/36)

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

Todos is an interface, that will be implemented in server module. But this class not only specifies java interface, but also specifies REST interface - it's describes which HTTP request may be executed on Todo resource. For Restler that decision especially important because it will allow client not to depend on server's implementation, but on it's interface solely.

But as everything in software world this decisin have drawback - in Java interfaces's methods paramaters do not writed into class files by default. So that parameters names could not be retrieved at runtime. This limitation can be circumvented in two ways: 
  1. Define parameter names in the annotation (i.e. `@PathVariable("id")`)
  2. In Java 8 we may add `"-parameters"` flag to javac to enforce it to write interface parametes into class-files.

In this tutorial we will choose the second way.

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
The server will be based on Spring Boot, so it will be defined in only two classes:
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

Starter class is simultaneously's configuration and entry point of the server. TodosController is trivial server implemenation, that uses in-memory map to store todos.

### Build
In the server's build file required dependencies are specified and added *application* plugin, so server can be packed and run as application.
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

The client are contained in the only class:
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

From all of this file we are interested in only 3 lines:
```java
ServiceBuilder builder = new ServiceBuilder("http://localhost:8080");
Service todosService = builder.build();
todos = todosService.produceClient(Todos.class);
```

In this lines we creating instance of class that implements Todos interface, that we use later to perform todos list operations.

### Build
In the client's build file required dependencies are specified and added *application* plugin, so server can be packed and run as application.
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

Running of client is a little complicated because when gradle starts applicatoin there are no console presented and we shoud to run it manually. But thanks to *application* plugin we need only to unzip created archive and run a script:
```bash
unzip client/build/distributions/client-0.1.0-SNAPSHOT.zip
client-0.1.0-SNAPSHOT/bin/client 
```

## Manual implementation of Todos interface
Without Restler we are need to manually implement Todos interface with such class:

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
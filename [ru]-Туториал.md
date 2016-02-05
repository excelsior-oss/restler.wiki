# Restler ToDo 
В этом туториале мы напишем простой сервер для управления списками дел и консольный клиент к нему.

Полная версия исходного кода доступна [здесь](https://github.com/excelsior-oss/restler-todo)

## Архитектура 
Наше приложение будет состоять из 3 частей: API, сервер и клиент. Сервер будет реализовывать API, а клиент будет от API зависить. Давйте расмотрим каждую из частей по отдельности.

![Restler ToDo Architecture](https://cloud.githubusercontent.com/assets/1336130/9005632/26b1bbdc-3799-11e5-8b4c-aacee3ababf6.png)

*Restler Todo Architecture*

![Restler ToDo Project Structure](https://cloud.githubusercontent.com/assets/1336130/9005644/432ad76c-3799-11e5-8325-dff587a964f0.png)

*Restler TodoProject Structure*

### Build
В корневом билд-файле содержатся только добавление к подпроектам плагина java, maven-репозиториев и указание java 1.8 как исходной и целевой версий java.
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
API у нас будет состоять из двух классов - Todo и Todos. Todo будет предствалять DTO, который передаётся между клиентом и сервером, а Todos будет описывать операции предстваляемые сервером.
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

Класс Todo в целом ничем не примечателен, заисключением того, что он иммутабелен а геттеры выкинуты в пользу открытых полей, т.к. в иммутабельном классе, вся логика, которая вам могла бы потребоваться в геттерах, может быть помещена в конструктор. 

От повторения имён параметров конструктора в аннотациях можно избавиться с помощю модуля Jackson Paranamer, но его поддержка ещё [не реализована](https://github.com/excelsior-oss/restler/issues/36)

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

Todos является интерфейсом, который будет имплементирован в модуле server. Но этот класс описывает не только интерфейс в терминах Java, но и интерфейс в терминах REST - а именно он описывает какие HTTP запросы могут быть выполнены над ресурсом Todo.  Для Рестлера такое решение особенно важно, т.к. позволит не тащить в зависимости проекта реализацю сервера, а только лишь его интерфейс. 

Но как и всё в мире разработки ПО это решение имеет свой недостаток, который заключается в том, что Java по умолчанию имена параметров методов интерфейсов не записываются в класс-файлы и как следтвие не могут быть извлечены в рантайме. Это ограничение можно обойти двумя путями: 
  1. Прописывать имена в аннотациях аргументв; 
  2. В Java 8 можно прописать флаг javac `"-parameters"`. 

В нашем примере мы воспользуемся вторым путём. 

### Build
В билде API мы добавляем необходимые зависимости и флажёк `-parameters`, котором говорилось в разделе **Code**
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
Для написания сервера мы воспользуемся Spring Boot-ом, что позволит нам определить его всего лишь в двух классах:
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

Класс Starter является одновременно и конфигурацией и ентри поинтом нашего приложения. Класс TodosController предаставляет собой тривиальную реализацию сервера, которая сохраняет Тудушки в мапе.

### Build
В билде сервера определяются его зависимости от Spring Boot и API, а так же указывается необходимая информация для того чтобы его можно запустить и упаковать как приложение.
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
Клиент представлен одним классом:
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
        SpringMvcSupport springMvcSupport = new SpringMvcSupport();
        builder.addJacksonModule(new ParanamerModule());		+        springMvcSupport.addJacksonModule(new ParanamerModule());
        Restler builder = new Restler("http://localhost:8080", springMvcSupport);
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

Из всего этого кода нас интересуют лишь 3 строчки:
```java
ServiceBuilder builder = new ServiceBuilder("http://localhost:8080");
Service todosService = builder.build();
todos = todosService.produceClient(Todos.class);
```

В этих строках создаётся экземпляр класса реализующего интерфейс Todos, который и используется для реализации всех операций со списком дел.

### Build
В билде клиента мы указываем его зависимость от Restler и API и указываем необходимую информацию для того, чтобы его можно было запустить и собрать как приложение.
```gradle
apply plugin: 'application'

mainClassName = 'org.restler.todo.client.TodoClient'

dependencies {
    compile 'org.restler:restler-core:0.2.0',
            project(':api')
}
```
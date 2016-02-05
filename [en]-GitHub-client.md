# GitHub client using Restler
In practice, it is not important for *Restler* what technology is actually used on server side, it's more important that endpoints could be described in terms (currently only) of *Spring MVC Controller*, and data structures in terms of *Java/Kotlin/Scala/Groovy* classes.

In this tutorial we are going to create a simple application in *Kotlin* that prints the programming languages used in not forked repositories of a given *GitHub* user.

You can check full source code [here](https://github.com/aleksey-zhidkov/restler-github-client)

# UserRepo DTO
And now let's consider the class that we will use to parse the response from *GitHub*:
```kotlin
1.    class UserRepo @JsonCreator constructor(
2.            val name: String,
3.            val fork: Boolean,
4.            val language: String?)
```
The responses from `https://api.github.com/users/{userName}/repos` will be parsed into instances of that class. We will ignore the major part of the response fields and use only 3 of them:

* `name` - repository name, used in debug output;
* `fork` - flag of the fork repository. We will filter out the forked repositories;
* `language` - used to early repository filtration that doen’t contain source code in know languages.

# GitHub 
Now let's consider `GitHub` class that will be used as a service descriptor.
```kotlin
1.    @RestController
2.    open class GitHub {
3.    
4.        @RequestMapping("/users/{userName}/repos")
5.        open fun userRepos(@PathVariable userName: String): List<UserRepo> = emptyList()
6.    
7.        @RequestMapping("/repos/{userName}/{repo}/languages")
8.        open fun repoLanguages(@PathVariable userName: String, @PathVariable repo: String): DeferredResult<Map<String, Int>> =
9.                DeferredResult<Map<String, Int>>()
10.    }
```
That class contains two methods that describe endpoints necessary for the retrieval of user repositories and repository languages lists.

Annotation `@RequestMapping` is used to set the template of the endpoint url, template variables are specified in the curly braces. A corresponding method parameter with the equal name and `@PathVariable` annotation should be specified for each template variable. To pass the request parameters, you can also add parameters with `@RequestParam` annotation, but it's not required in our example.

Please pay your attention at `repoLanguages` method result type - `DefferedResult`. That type has special support in *Restler*, and methods which return that type are executed in the separate thread pull. That *Restler* feature allows us to parallelize repository languages requests without any additional code lines.

In case of *Java* development it is better to describe a service using interface, but *Kotlin* currently does not support *Java 8* feature that allows to write interface method parameter names into bytecode. That limitation may be avoided by duplicating the parameter names in the `@PathVariable` annotations, but as that information is likely to be changing, avoiding of that duplication is more important than a small noise in the form of the fake method bodies.

# The main code
Here goes the code that solves our problem:
```kotlin
1.    fun main(args: Array<String>) {
2.        val springMvcSupport = SpringMvcSupport().
3.            addJacksonModule(ParanamerModule())
4.        val github = Restler("https://api.github.com/", springMvcSupport).
5.            build().
6.            produceClient(GitHub::class.java)       
7.        val userName = if (args.size() > 0) args[0] else "aleksey-zhidkov"
8.        val userRepos = github.userRepos(userName)
9.    
10.        val userLngs = userRepos.
11.                filter { it.language != null && !it.fork }.
12.                map { Pair(it.name, github.repoLanguages(userName, it.name)) }.
13.                flatMap {
14.                    val (name, res) = it
15.                    while (!res.hasResult()) Thread.sleep(100)
16.                    println("$name: ${res.getResult()}")
17.                    (res.getResult() as Map<String, Int>).keySet() }.
18.                toSet()
19.        println("User languages: $userLngs")
20.    }
```
Let's consider the code piece by piece.

Lines 2-6: we create service builder, add *Jackson Paranamer* module (required to avoid duplication of UserRepos's constructor parameter names in `@JsonParameter` annotations), build service and create the client on the base of `GitHub` class.

Lines 7-8: we check whether *GitHub* user name was specified and if not, we use `"aleksey-zhidkov`" as default user. Then we retrieve given user *GitHub* repository list.

Lines 10-19: contain the meat (main part) of our application, so let's consider each line:

10. `val userLngs = userRepos.` - declaration of the variable that contains the user language list.
11. `filter { it.language != null && !it.fork }.` - filtration of repositories that are forks or have non-recognizable language.
12. `map { Pair(it.name, github.repoLanguages(userName, it.name)) }.` - transformation of each repository into pair [Name, Languages List]. Thanks to the `DeferredResult` return type of `repoLanguages` method the call is asynchronous.
13. `flatMap {` - transformation of list of repository programming languages list into flat list of all programming languages used in all repositories with duplicates.
14. `val (name, res) = it` - unpack pairs into the local variables for convenience.
15. `while (!res.hasResult()) Thread.sleep(100)` - dirty, but easy way to await asynchronous call.
16. `println("$name: ${res.getResult()}")` - debug output of each repository name.
17. `(res.getResult() as Map<String, Int>).keySet() }.` - *GitHub* returns a map language -> bytes count, but we get only the keys from that map.
18. `toSet()` - the easy way to deduplicate list.
19. `println("User languages: $userLngs")` - print the result.

# Conclusion
In this tutorial we consider how *Restler* can be used to write a program of only 34 lines that can asynchronously retrieve data form *GitHub* API without any line of boilerplate for HTTP requests execution or the parallel programming.
# Backend Development with Kotlin
The pros & cons for developing backend applications with Kotlin are listed in this section. First we take a look at the good and bad parts when it comes to general backend application development. Then we will go through topics specifically on working with Spring Framework.

## The Good Parts

### Modern Language Features and Easy-to-use Standard Libraries 
Kotlin supports many language features you will expect from a modern general purpose programming language. It comes with a well-designed standard library that is easy-to-use and provides sensible default values for most use cases (e.g. use `UTF-8` as default charset Reader/Writer).

### Extension Functions
When working with third party libraries, in Java we usually write a lot of utility/helper methods for providing reusable code blocks under our context. These methods usually takes a target object as first argument and other arguments for doing things with that object. In this case, it makes more sense and is also more readable if we can just add a custom method to the target object. For example, say we want to write a method `getUser` for getting `User` object from `HttpServletRequest` without worrying about attribute key and type casting. In Java we may write the method like this:
```java
private static final Stirng KEY_USER = "KEY_USER";
public User getUser(HttpServletRequest req) {
    return (User) req.getAttribute(KEY_USER);
}


HttpServletRequest req = ...;
User user = getUser(req);
```
Having to write `getUser(req)` instead of `req.getUser()` is a little bit awkward and makes the code less straightforward. In Kotlin, we can use extension functions to solve this kind of problems:
```kotlin
private val KEY_USER = "KEY_USER"
fun HttpServletRequest.getUser(): User? {
    /* 'this' refers to the class being extending */
    return getAttribute(KEY_USER)
}


val req: HttpServletRequest = ...
val user = req.getUser()
```

Under the hood, an extension function is compiled to an utility function that takes the receiver type (the type being extended) as the first argument, while other user defined arguments comes after the receiver type. Hence, extension functions can not be overrided and can only access public members of the receiver type. Visibility of extension functions can be restricted by [visibility modifiers](https://kotlinlang.org/docs/reference/visibility-modifiers.html) (e.g. `private`) just like regular functions. So we can write as many extension functions as we want to improve code readability or add contextual/extra API to an existing type without worrying about polluting the receiver.

Kotlin standard library enhances JDK classes by providing extension functions rather than extending, wrapping, or re-implementing. For example, we can read/write a file super easy using the extension functions:
```kotlin
val file = File("/path/to/file/foo.txt")     // java.io.File

// Write file
file.printWriter(Charset.ISO_8859_1).use { pw ->
    pw.println("Hello World!")
}

// Read file
file.bufferedReader().use { lines: Sequence<String> ->
    lines.forEach(System.out::println)
}

// Note:
// 1. The extension function 'use' encapsulates the try-catch-finally logic which is usually needed when working with I/O
// 2. Sequence<T> is a java.util.Stream<T> analog in Kotlin
```


### DSL
Kotlin allows us to put lambda parameter outside parenthesis if lambda is the last argument. For example, `doSmth(a, {b -> ...})` can also be written as `doSmth(a) {b -> ...}`. Along with extension functions and operator overrides, we can create type-safe DSL APIs which are simple to understand and convenient for building components.

Here are some examples of existing Kotlin DSL libraries:

- [Anko Layouts](https://github.com/Kotlin/anko/wiki/Anko-Layouts)  - programmatically building Android layout
```kotlin
verticalLayout {
    padding = dip(30)
    editText {
        hint = "Name"
        textSize = 24f
    }
    editText {
        hint = "Password"
        textSize = 24f
    }
    button("Login") {
        textSize = 26f
    }
}
```

- [Spring Kofu](https://github.com/spring-projects/spring-fu) - Spring application configuration
```kotlin
val app = application(WebApplicationType.SERVLET) {
	logging {
		level = LogLevel.DEBUG
	}
	beans {
		bean<SampleService>()
	}
	webMvc {
		port = if (profiles.contains("test")) 8181 else 8080
		router {
			val service = ref<SampleService>()
			GET("/") {
				ok().body(service.generateMessage())
			}
			GET("/api") {
				ok().body(Sample(service.generateMessage()))
			}
		}
		converters {
			string()
			jackson {
				indentOutput = true
			}
		}
	}
}

```
- [Kotlin DSL for HTML](https://github.com/Kotlin/kotlinx.html)
```kotlin
 val htmlString = html {
        head {
            title {+"XML encoding with Kotlin"}
        }
        body {
            h1 {+"XML encoding with Kotlin"}
            p  {+"this format can be used as an alternative markup to XML"}

            // an element with attributes and text content
            a(href = "http://kotlinlang.org") {+"Kotlin"}

            // mixed content
            p {
                +"This is some"
                b {+"mixed"}
                +"text. For more see the"
                a(href = "http://kotlinlang.org") {+"Kotlin"}
                +"project"
            }
            p {+"some text"}

            // content generated by
            p {
                for (arg in args)
                    +arg
            }
        }
    }
```
See below resources for knowing further about writing Kotlin DSL:
- [KotlinConf 2018 - Creating Internal DSLs in Kotlin by Venkat Subramaniam](https://youtu.be/JzTeAM8N1-o) - YouTube 
- [KotlinConf 2018 - Next Level DSLs by Aaron Sarazan](https://youtu.be/Rvx_BfG3NDo) - YouTube 
- [Kotlin in Action, Chapter 11](https://livebook.manning.com/book/kotlin-in-action/chapter-11) - Textbook Free Preview
- [Building DSLs in Kotlin](https://www.baeldung.com/kotlin-dsl) - Guide 


### Coroutines for Asynchronous Programming
Kotlin coroutines is an language feature designed for asynchronous programming. Coroutines can be seen as very lightweight threads and you can spin up millions of coroutines at the same time. It supports most asynchronous programming pattern like async-await, channels, yield, actor, streams, etc. Most importantly, it give us the ability to write asynchronous code in our familiar imperative style. Spring will start support writing WebFlux controller using kotlin coroutines in version 5.2. Please see the [official document](https://kotlinlang.org/docs/reference/coroutines-overview.html) for more detail and resources.

## The Bad Parts
Most bad parts come from consuming or providing Java APIs from Kotlin

### Database Entity Modeling Might be Tricky
Because most DB entity object mapping libraries are implemented in Java, we must be extra cautious when using them with Koltin classes.

For example, when putting annotations on Kotlin properties, depending on the `@Target` declaration on that annotation, it may be put on either property field or property getter/setter methods in the compiled byte code (see [official document](https://kotlinlang.org/docs/reference/annotations.html) for more detail).

Another example is Kotlin requires us to explicitly define the nullability of a property, which may not quite fit into the designed programming model of that library. In JPA, we must declare a entity class' id property as nullable in order to use `null` as id for new entities. As a result, we are forced to use safe calls or not null assertions to access the id property although we know in most cases the id will never be `null` for a retrieved entity.

Read more about JPA data modeling with Kotlin:
https://www.baeldung.com/kotlin-jpa  
https://dzone.com/articles/kotlin-data-classes-and-jpa  
https://kotlinexpertise.com/hibernate-with-kotlin-spring-boot/  
https://discuss.kotlinlang.org/t/best-practice-for-hibernate/11506  

### Generally Not a Good Idea to Consume Kotlin APIs from Java
Although it's 100% fine to access Kotlin APIs from Java code, most of the time you will find it isn't that convenient. 

For example, in Java, `null` can be assigned to any variable or passed as any method argument that is not declared as primitive type. We may accidentally assign `null` to a Kotlin property or use `null` as a function parameter which was not declared as nullable in Kotlin. This kind of mistakes can only be found at runtime when the implicit null check added by Kotlin compiler throws a NullPointerException.

Another case is function default parameters. In Kotlin, whenever a parameter is not supplied by the caller, default parameter can come to the rescue. Under the hood, this feature is done by inlining default parameter value to the call site at compile time instead of enhancing the function to populate default parameter value at runtime. As Java compiler does not have this feature, a client that consuming a 5 parameter Koltin function using Java will have to pass all 5 parameters no matter what default parameters are declared in Kotlin.

It is generally not a good idea to consume Kotlin APIs from Java, unless those APIs are specifically designed for this kind of use case.

### Better Has Coding Style Guidelines
Kotlin supports both functional and object oriented programming model and has a very flexible syntax. This means code that does has the exact functionality may look very different. It is better to have a shared coding style guideline across different teams defining how we should organize our code and what kind of convention we should adhere to when there are multiple choices. Otherwise our code may become a mess very quickly.

For example, these three functions all does the exact same thing:
```kotlin
fun placeOrder1(cust: Customer, prodList: List<Product>) : Order {
    val order = Order().apply {
        customer = cust
        products = prodList
        created = Instant.now()
    }
    orderRepo.save(user)
    logger.info("Order {} created", order.id)
    return order
}

fun placeOrder2(cust: Customer, prodList: List<Product>) : Order {
    val order = Order()
    with(order) {
        customer = cust
        products = prodList
        created = Instant.now()
        
        orderRepo.save(this)
        logger.info("Order {} created", id)
    }
    return order
}

fun placeOrder3(cust: Customer, prodList: List<Product>) : Order {
    return Order()
        .apply {
            customer = cust
            products = prodList
            created = Instant.now()
        }
        .let { orderRepo.save(it) }
        .also { logger.info("Order {} created", it.id) }
}
```

## About Performance

### Runtime Benchmarks
Please see these resources:
- [Java vs. Kotlin — Part 1: Performance](https://medium.com/@bards95/comparative-evaluation-of-selected-constructs-in-java-and-kotlin-part-1-dynamic-metrics-2592820ce80)
- [KotlinConf 2017 - The Cost of Kotlin Language Features by Duncan McGregor](https://youtu.be/ExkNNsDn6Vg)


### Build Performance
This table shows the compilation time of a Spring Boot 2.1 Web MVC application developed by pure Kotlin.

|Source Files| Total Lines    |Jar size |Fat jar size | Compilation Time| Command            |
| ---------- | -------------- | ------- | ----------- | --------------- | --------------- |
|278         | 14.9k          |1.66 MB  |68.0 MB      | 31.750 s        |`mvn clean compile`|

Other resources:
- [Measuring Kotlin Build Performance at Uber](https://eng.uber.com/measuring-kotlin-build-performance/)

## Working with Spring

### Spring First Class Support for Kotlin
*The Spring Framework provides first-class support for Kotlin that lets developers write Kotlin applications almost as if the Spring Framework were a native Kotlin framework.* 

*Kotlin extensions provide the ability to extend existing classes with additional functionality. The Spring Framework Kotlin APIs use these extensions to add new Kotlin-specific conveniences to existing Spring APIs.*

*The Spring Framework also takes advantage of Kotlin null-safety to determine if a HTTP parameter is required without having to explicitly define the required attribute. That means `@RequestParam name: String?` is treated as not required and, conversely, `@RequestParam name: String` is treated as being required. This feature is also supported on the Spring Messaging `@Header` annotation.*

-- From [Spring Framework Reference](https://docs.spring.io/spring/docs/5.1.9.RELEASE/spring-framework-reference/languages.html#kotlin)

Please see Spring Framework reference for more detail.

Other resources:
- [KotlinConf 2018 - Kotlin and Spring Boot, a Match Made in Heaven by Nicolas Frankel](https://youtu.be/pSiZVAeReeg)
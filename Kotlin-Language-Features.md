# Kotlin Language Features

## Why Kotlin

**Please read this Medium post "[Why you should totally switch to Kotlin](https://medium.com/@magnus.chatt/why-you-should-totally-switch-to-kotlin-c7bbde9e10d5)" first for a quick review of Kotlin features before you continue.**

##
Below are some additional information that may not have been mentioned in the post. We do not go through basic syntax here.

### Null Safety
Kotlin incorporates nullable types into it's type system. We must explicitly define whether a variable, argument, or return type is nullable or not. For accessing nullable variables, we are forced to write null-safe code by using safe calls (`?.`, like in Groovy), not null assertions (`!!`), or explicit null check by `if`/`when`. Please read the [official document](https://kotlinlang.org/docs/reference/null-safety.html) for more details.

```kotlin
val name: String = "..."         // non-null String
val nullableName: String? = ...  // nullable String

val name1: String = null           // WON'T COMPILE
val nullableName: String? = null   // ok

// Not safe call, WON'T COMPILE
nullableName.toUpperCase()

// Safe call, the chained methods will only be called if its reciver is not null
nullableName?.toUpperCase()?.trim() // return type: String?

// Provide default value using '?:' operator
nullableName?.toUpperCase()?.trim() ?: "UNKNOWN"  // return type: String

// Not null assertion (tell compiler to let us do unsafe call)
// It will throw NPE (with meanful message) if 'nullableName' is null
nullableName!!.toUpperCase().trim()

// Explicit null check (with smart cast)
if (nullableName != null) {
    
    // nullableName is guaranteed not null here
    // smart cast by compiler: String? -> String
    
    val upperCaseName = nullableName.toUpperCase() // ok
}

```

### About Java Primitive Types
There are **no** primitive types from Kotlin's perspective. All Java primitive types (`byte`, `short`, `int`, `long`, `float`, `double`, `char`) are modeled using object (reference type) in Kotlin. However, during compilation, Kotlin compiler will use java primitive types whenever possible unless a **nullable reference** is needed or **generics** are involved.

```kotlin
var count1: Int = 1             // int
var count2: Int? = 2            // Integer
var list: List<Int> = listOf()  // List<Integer>
```

### Operator Overloading
[Kotlin allows us to provide implementations for a predefined set of operators on our types](https://kotlinlang.org/docs/reference/null-safety.html), such as `+`, `-`, `*`, `/`, etc.

### No Static
Kotlin does not have the concept of `static`. However, most `static` use cases in Java can be fulfilled by using:
1.  **package level functions/variables**  
    Kotlin allows declaring functions/variables at package level.
2.  **singleton object**  
    Singleton object is a compiler assisted singleton class declaration, like how `object` keyword works in Scala. See the [official document](https://kotlinlang.org/docs/reference/object-declarations.html) for details.
3. **companion object of regular class or interface**  
   Companion object is an anonymous (sort of) singleton object bound to a class. Say you have a class `A`, you can reference to its companion object by `A` or `A.Companion`

*Java*
```java
package test;

public class SomeContext {
    public static final String SOME_KEY = "someKey";

    public static String utilityMethod(Object arg) {
        String result = arg.toString(); // do something with arg
        return result;
    } 
}
```

*Kotlin*
```kotlin
// 1. Package level function/variable

package test

val SOME_KEY = "someKey"

fun utilityMethod(arg: Any): String {
    val result = arg.toString(); // do something with arg
    return result;
}

// -- usage --

// call it directly from the same package
SOME_KEY
utilityMethod(...)

// call by full qualified name from other packages
test.SOME_KEY
test.utilityMethod(...)

// or use import
import test.SOME_KEY
import test.utilityMethod

SOME_KEY
utilityMethod(...)
```
```kotlin
// 2. Singleton object

object SomeContext {
    val SOME_KEY = "someKey"

    fun utilityMethod(arg: Any): String {
        val result = arg.toString(); // do something with arg
        return result;
    }
}

// -- usage --

// like how we access static members in Java
SomeContext.SOME_KEY
SomeContext.utilityMethod(...)
```
```kotlin
// 3. Companion object of class or interface

class SomeContext {

    companion object {
        val SOME_KEY = "someKey"

        fun utilityMethod(arg: Any): String {
            val result = arg.toString(); // do something with arg
            return result;
        }
    }

    fun instanceMethod() = ...
}

// -- usage --

// like how we access static members in Java
SomeContext.SOME_KEY
SomeContext.utilityMethod(...)

// You can also specify 'Companion' explicitly
SomeContext.Companion.SOME_KEY 
SOmeContext.Companion.utilityMethod(..)
```

### Functions
In kotlin, functions (methods in Java) are first class members and can be assigned to variables or passed around as arguments.

#### Extension Functions
***Kotlin provides the ability to extend a class with new functionality without having to inherit from the class or use design patterns such as Decorator.** This is done via special declarations called extensions. For example, you can write new functions for a class from a third-party library that you can't modify. Such functions are available for calling in the usual way as if they were methods of the original class.* -- [official document](https://kotlinlang.org/docs/reference/extensions.html)

Example:
```kotlin
// We want to extend class 'A' with a function named 'foo'

// declare
fun A.foo() : Int { ... }

// use
val a: A = ...
val result: Int = a.foo()         // calling it directly from instance

```

#### Inline Functions
Body of inline functions are inlined to call site during compilation. This allows us to write functional style code without worrying about the performance penalties comes with function calls like stack frame creation or lambda object instance creation. Please see [official document](https://kotlinlang.org/docs/reference/inline-functions.html) for more detailed explanation of it's benefits.

As an example, we take a look at the `takeIf` inline function in Kotlin standard library:

```kotlin
public inline fun <T> T.takeIf(predicate: (T) -> Boolean): T? {
    return if (predicate(this)) this else null
}

// we write like this
val score: Int = ...
val displayScore = score.takeIf { it > 60 }?.toString() ?: "TOO LOW"

// the compiled code looks like this
val score: Int = ...
val displyScore = ( if(score > 60) score else null )?.toString() ?: "TOO LOW"

// Note:
// 'it' is the implicit arg name for one-arg lambda when no arg name is explicitly specified 
```
Here is a real-world use case example:
```kotlin
val userId : String = ...

val isUserActive = userId
    .takeIf { it.isNotBlank() }      // take if it is not blank
    ?.let { UserRepo.findById(it) }  // let user repo find it by id
    ?.active ?: false                // get 'active' value or default to false
    
// The compiled code will be effectively like this, much more verbose
val isUserActive: Boolean 
if (userId.isNotBlank()) {
    val user: User? = UserRepo.findById(userId)
    if (user != null) {
        isUserActive = user.active
    } else {
        isUserActive = false
    }
} else {
    isUserActive = false
}

```

Read more: https://www.baeldung.com/kotlin-inline-functions

#### Reified Generic
Because inline functions are inlined to the call site, Kotlin compiler can infer the actual type passed as type parameter from its context. By using this feature we can write code that looks like there is no generic type erasure. Please see the [offical document](https://kotlinlang.org/docs/reference/inline-functions.html#reified-type-parameters) for more detail.

Example:

Java 
```java
// declare
public <T> T fromJson(String json, Class<T> clazz) {
    return new Gson().fromJson(json, clazz);
}

// use
SomeObj obj = fromJson("{...}", SomeObj.class);

```
Kotlin
```kotlin
// Java analog

// declare
fun <T> fromJson_javaAnalog(json: String, clazz: Class<T>): T {
    // Kotlin does not require 'new' keyword for constructing new objects
    return Gson().fromJson(json, clazz) 
}

// use
val obj = fromJson_javaAnalog("{...}", SomeObj::class.java)


// Note:
// 'SomeObj::class' will return a KClass<SomeObj> instance (Kotlin's java.lang.Class analog), like we call 'SomeObj.class' in Java
// 'KClass<SomeObj>.java' returns java.lang.Class<SomeObj>
```
```kotlin
// Inline Function with reified generics

// declare
inline fun <refied T> fromJson(json: String): T {
    // Because the code is inlined, compiler can swap T with the actual type used at the call site, hence we can call T::class here
    return Gson().fromJson(json, T::class.java)
}

// use
val obj2 = fromJson<SomeObj>("{...}") // in Kotlin we put type param AFTER function name
```

#### Infix Notation
*Functions marked with the infix keyword can also be called using the infix notation (omitting the dot and the parentheses for the call).* -- [official document](https://kotlinlang.org/docs/reference/functions.html#infix-notation)
By using infix notation, we can write codes like this :
```kotlin
// Exposed - Kotlin SQL Library (https://github.com/JetBrains/Exposed)

// Instead of writing like this
val query = SomeTable.select {
    column1.eq("abc").and(column2.greater(60)).and(column3.notNull())
}

// We can write like this
val query = SomeTable.select {
    column1 eq "abc" and (column2 greater 60) and column3.notNull()
}

```
Read more: https://www.baeldung.com/kotlin-infix-functions

### Delegation

*The Delegation pattern has proven to be a good alternative to implementation inheritance, and Kotlin supports it natively requiring zero boilerplate code.* -- [offical document](https://kotlinlang.org/docs/reference/delegation.html)

#### Implementation by Delegation
```kotlin
interface Base {
    fun print()
}

class BaseImpl(val x: Int) : Base {
    override fun print() { print(x) }
}

class Derived(b: Base) : Base by b
```
Using this feature we can easily create wrappers for an existing implementation or compose classes without having to write any delegation call.

#### Property Delegation
Property delegation is also supported. Kotlin standard library uses this feature to provide a `lazy` function for lazy property evaluation. Please see the [official document](https://kotlinlang.org/docs/reference/delegated-properties.html) for futher information.
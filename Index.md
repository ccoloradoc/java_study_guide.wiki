# Oracle Certified Associate
## Java
### Benefits of java
- __Object Oriented__: All code is defined in classes and most classes can be instantiated.
- __Encapsulation__: Supports access modifiers in order to protect unintended access and modification to key instance variables.
- __Platform independent__: Java is an interpreted languages because is compiled into bytecode that can be run in JVM in any OS.
- __Robust__: memory management prevents leaks and have garbage collector.
- __Simple__: Intended to be simpler than C++.
- __Secure__: Code runs in VM making hard to access actual computer.

### Main method and execution
- Java program begins execution with its *main* method.
- Access modifier must be *public* as it can be accessed outside package.
- *main* method must be *static* so it can be executed without creating an instance.
- It is a good practice to define *void* *return type* since program does not change state of program.
- *main* method may receive an array of *String* arguments
```java
  public class MyClass {
    public static void main(String[] args) {
      System.out.println("Hello World");
    }
  }
```
- Class can be compiled as:
```
  > javac MyClass.java
```
- Class can be executed as:
```
  > java MyClass
```
- You can pass parameters as:
```
  > java MyClass Cristian Colorado Cervantes
  # where args = ["Cristian", "Colorado", "Cervantes"]

  > java MyClass "Cristian Colorado Cervantes"
  # where args = ["Cristian Colorado Cervantes"]
```

#### Classes v. Files
- Files have extension .java
- Each file can have many class definitions but only one public.
- File name and public class name must be the same (case sensitive).

### Java Data Types
#### Primitive Types
Java provides 8 java primitives:

Keyword | Type | Default
--- | --- | ---
boolean | true or false | false
byte | 8 bit | 0
short | 16 bit | 0
int | 32 bit | 0
long | 64 bit | 0L
float | 32 bit | 0.0f
double | 64 bit | 0.0
char | 16 bit | /u000
*Default values are for class and instance variables, local variables are not initialized.*
#### Literals
- Numbers written directly in code are call literals
- Java assumes every integer literal is an *int*, you have to add L to express literal is *long*
- Java assumes every floating point literal is *double*, you have to add f to express literal is *float*.
- Consequences of assigning literals to wrong  primitives:
```java
  long max = 3123456789; // Compilation error: Integer number is too large
  long max = 3123456789L; // Success

  float pi = 3.1416; // Compilation error Incompatible types float and double
  float pi = 3.1416f; // Success
```
- You can define numbers using different base
```java
  int octal = 017; // Octal prefix 0
  int hex = 0x2F; // Hexadecimal prefix 0x or 0X
  int binary = 0b1010; // Binary prefix 0b or 0B
```
- Since Java 7, you can add underscore to a literal for readability i.e: `1_000_000.0` or `1_0_0_0_0.0_0` `¯\_(ツ)_/¯` .
- *Exceptions*: You cannot add underscore at beginning and end of a literal, after or before a decimal point.

#### References types
- A *reference type* refers to an object, this is the location of object in memory heap.
- A reference can be assigned to another object of the same type.
- A reference can be assigned to a new object using *new* keyword.
- Reference types can be assigned to *null*.
- Reference types can be use to call methods when they do not point *null*.

### Declaring variables
- A variable is a name for a piece of memory that stores data.
- In order to declare a variable you state the variable type and identifier.
- You can also initialize the content in same line.
```java
  String age;
  String name = "Cristian";
```
- You can declare multiple variables in same line and assign a value, however they have to share type.
```java
  String s1, s2;
  String s3 = "this", s4 = "that";
  String s5 = "other", s6;
  int i1, String s7; // Compilation Error
```

### Identifiers
  - The name must begin with a letter or a symbol `$` or `_` .
  - Subsequent characters can be numbers or letters.
  - You cannot use same name as java *reserved word*.

### Initializing variables
#### Local variables
- A local variable is a variable defined within a method or code block.
- Local variables must be initialized before use otherwise you will receive a compile error.

#### Instance and class variables
- *Instance variables* are also called fields and are in object scope
- *Class variables* are declared using *static* keyword and can be shared among several objects.
- Instance and class variables does not require to initialize them, they get a default value when declaring (*see primitives table*).

### Variable scope
- __Instance variables__: in scope from declaration until object is collected by garbage collector.
- __Class variables__: in scope from declaration until program ends.
- __Local variable__: have the scope of the code block where it was defined (including method parameters).
```java
  public void myMethod(boolean parameter) { // parameter accessible from all method
    int methodScopeVariable = 10;
    if(parameter) {
      int ifScopeVariable = methodScopeVariable * 10; // Can access outer scope
      {
        int codeBlockVariable = ifScopeVariable * 10; // Can access outer scope
      }
      codeBlockVariable = 100; // Compilation error cannot find variable
    }
    ifScopeVariable = 100; // Compilation error cannot find variable
  }
```


### Classes
#### Classes v. Objects
- A class is a blueprint
- Methods and fields are members of a class.
- fields hold the state of the program, methods operate on that state.
- An object is a runtime instance of a class in memory.
- An object can be created using *new* keyword followed by name of the class and parenthesis `new Book();` .
#### Ordering elements in classes
1. Package declaration (not required)
2. Import statements (not required)
3. Class declaration

#### Constructor
- Constructor is an special method used to initialize the state of an object.
- The name of the constructor must match the name of the class.
- Constructor does not have *return type*.

#### Garbage collector
Garbage collector is responsible of removing object from memory
Object is eligible to be removed when:
  - there are no more reference to it
  - reference have gone out of scope

Object has a `finalize` method that will be call once garbage collector is ready to remove object, it is run once or zero times as there is no guaranty.

#### Instance initializer blocks
- Initializer blocks are defined within a class at the level of fields and methods
- There can be any number of initializer blocks in any order

#### Order of initialization
- Fields and instance initializer blocks are run are run in the order that appear on class
- Constructor runs after field and initializer blocks



#### Packages
- Java organize classes in packages, a class must be import in order to be used.
- You can import a class using *import* keyword and indicating package and class.
```java
  import java.util.Random;
  public class MyClass {
    public static void main(String []args) {
      Random r = new Random();
    }
  }
```
- You can use wildcards to import all classes in the package (In fact, java make available all classes to the current class but it only loads all that are actually used).
```java
  import java.util.*;
  public class MyClass {
    public static void main(String []args) {
      Random r = new Random();
    }
  }
```
- Wildcard does not import subpackage classes.
- Java imports automatically all classes in current package
- Java imports automatically *java.lang*
- You cannot import classes with same name unless you are specific about which one you will use.
```java
  // Case 1 - Naming conflict
  import java.util.Date;
  import java.sql.Date; // Compilation Error

  // Case 2 - Naming conflict
  import java.util.*;
  import java.sql.*; // Compilation Error

  // Case 3
  import java.util.Date;
  import java.sql.*;  // Success
```
- You can define a package using *package* keyword.
```java
  package com.colorado;
  public class Book {}
```
- If we are to compile above class from `C:/root` path then class must be saved in path `C:/root/com/colorado` then:
```bash
  javac C:/root/com/colorado/Book.java
```
#### Comments
- Single line
```java
  // start with two slashes and continue until end of line
```
- Multiple line: Starts with `/*` and continues until first `*/`
```java
  /*
  * Every new line can start with * as a readability convention but not needed
  */
```
- Javadoc comment: Starts with `/**` and continues until first `*/`
``` java
  /**
  *   This is a comment to be interpreted by javadoc application
  *   @auhor: It can contain some labels for java doc
  */
```

#### Method signature

```java
  public int count() {
    return counter++;
  }
```

- modifier accessor
- return type
- method name
- parameters

## Statements
### If statement
If statement will evaluate a boolean expression and based on the result will execute one branch of code.
```java
if(booleanExpression) {
    // Code block
} else {
    // Code block
}
```
__Common pitfall__
In below example assignment expression return a true value therefore it always execute if code block.
```java
if(variable = true) {
    // Block code
}
```
### Ternary operators
First operator must be a boolean expression, second and third must be a expression that returns a value.
```java
booleanExpression ? expressionIfTrue : expressionIfFalse;
```
There is no requirement for second and third be same data type unless there is an assignment operator involved:
```java
System.out.println(y > 5 ? 12 : "String"); // Valid because println overriding
int x = y > 5 ? 12 : "String"; // Does not compile
```
__Common pitfall__ Only one expression will be evaluated
```java
int x = 0, y = 0;
System.out.println(true ? x++ : y++); // 0
System.out.println(x + "-" + y); // Output 1 - 0
```
### Switch
Switch statement allows you to decide between several branches  of code based on a variable value:
```java
switch(variableToTest) {
    case constantExpression:
        // Code block
        break;
    ...
    default:
      // Code block
}
```
__Variable__
- Integers or any number that can be promoted to integer (byte, short, char).
- *enum* values (Java 5).
- *Strings* (Java 7).
- Primitive numeric wrapper classes (Java 7).

__Constant__: Compile time constant
  - Literals
  - Enum constants
  - Final constant variables.

### While
```java
while(booleanExpression) {
    // Code block
}
```
### Do-while
```java
do {
  // Code block
}while(booleanExpression)
```
### For
#### Basic
```java
for(initialization; booleanExpression; updateStatement) {
  // Code block
}
```
Execution order:
- Initilization statements
- booleanExpression is evaluated
- Code block executed
- updateStatement executed.

__Facts__: Initialization statement can declare initialize or declare variables, variables declared will be in scope of for code block only.
```java
  // A) variables declared outside therefore scope will be wider
  int i = 0, j = 0;
  for(i = 0, j = 0) {}
  // B) variables in scope of for code block
  for(int x = 0, y = 0, z = 0; ... ; ...) {}
  // C) Initialization declaration follow inlin declaration rules
  for(int x = 0, double = 2.0; ... ; ...) {} // Compilation error
  // D) Valid infinite loop
  for( ; ; );
```

### For-Each
```java
for(<data type> variableName : arrayOrCollection) {
  // Code block
}
```
Designed to operate over arrays or Collection objects.
```java
java.util.List<String> list = new ArrayList<String>();
list.add("Cristian");
for(int item : list) { // Compilation error
  // Code block
}
```
Iterator data type must be compaible with collection content.
#### Advanced flow control
##### Optional labels
A label is an optional pointer to the head of a statement. Labels are used to allow application to jump to that line.
```java
OUTER_LOOP: for(int[] array: complexArray) {
  INNER_LOOP: for(int i = 0; i < array.length; i++) {
    System.out.println(array[i]);
  }
}
```
##### Break statement
Break statement transfer flow out to the enclosing statement.
```java
optionalLabel: while(booleanExpression) {
  // Code block
  break optionalLabel;
}
```
If no label provided, it will transfer control to the closest code block end.
```java
switch(variable) {
  case 1:
    // Code block
    break;
}
```
If label is provided flow control is sent to the close of the code blocks
```java
  OUTER_LOOP: for(int i = 0; i < list.length; i++) {
    INNER_LOOP: for(int j = 0; j < list[i].length j++) {
      if(list[i][j] == searchValue) {
        break OUTER_LOOP; // Stop both loops
      }
    }
  }
```
##### Continue Statements
Continue statement complete the execusion of current loop
```java
optionalLabel: while(booleanExpression) {
  // Code block
  continue optionalLabel;
  // Code block
}
```

##### Statements and advanced flow
Statement | Label | Unlabeled Break | Continue
--- | --- | --- | ---
if | Y | N | N
while | Y | Y | Y
do-while | Y | Y | Y
for | Y | Y | Y
switch | Y | Y | N

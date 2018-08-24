### Operators
#### Operator precedence
Operator | Symbol
--- | ---
Post-unary | expression++, expression--
Pre-unary | ++expression, --expression
Other unary | ~, +, -, !
Multiplication, division, module | * , / , %
Addition, subtraction | +, -
Shift operators | <<, >>, >>>
Relational operators | >, <, >=, <=, instanceof
Equal, not equal | ==, !==
Logical operator | &, ^, OR
Short-circuit | &&, OR
ternary operations | expression ? expression : expression
assignment operators | =, +=, -=, * =, /=, etc

#### Numeric promotion rules

1. If two values have different data types it ill automatically promote one of the values to the larger of the two values.
2. If one of the values is integer and other floating point, it will automatically promote integer to floating point.
3. Smaller data types (char, byte, small) are promoted to *int*
4. At the end of promotion all values will be same data type and result will be that same data type.

##### Common pitfalls
- `a` and `b` have been promoted to *int* therefore result is *int*
```java
short a = 10;
short b = 10;
short r = a + b; // Compilation error
```
- Cast operator has highest preference therefore `a` is cast to *byte* then to *int* as well as `b` therefore result is *int*
```java
byte a = 10;
byte b = 10;
byte r = (byte) a + b;
```
#### Increment and decrement operators
- Pre-unary: Perform operation and return value
```java
int a = 10;
System.out.println(++a); // Output: 11
```
- Post-unary: Return current value and then increment and replace value in variables
```java
int a = 10;
System.out.println(a++); // Output: 10
System.out.println(a); // Output: 11
```
#### Assignment operators
Java will automatically promote from smaller to larger data types  and it will throw exception if you try to assign largest to smaller.
```java
short x = 10;
int y = x; // promoted to int
short z = 1921222; // To large for short
```
The assignment itself is an expression therefore it returns a value that can be assigned:
```java
long x = 5;
long y = (x = 3);
System.out.println(x); // Output 3
System.out.println(y); // Output 3
```
#### Logical operators
- Logical operators can be applied to numeric and boolean values.
- When applied to numeric values they are also know as *bitwise operator*.
- *short circuit* operators (&&, ||) work similar, but right expression may never be executed if result can be calculated using only left epression.
#### Equality operators
When comparing two numeric primitives, one of the primitives will be promoted to the one with bigger precision.
```java
boolean result = 5 == 5.0; // 5 is promoted to int then to double
```
When comparing two objects, it will compare reference not content.
```java
File f1 = new File("oca.pdf");
File f2 = new File("oca.pdf");
File f3 = f1;
System.out.println(f1 == f2); // Output false
System.out.println(f1 == f3); // Output true
```
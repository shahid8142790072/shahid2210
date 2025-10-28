# Operators in Dart

Operators are special symbols that perform operations on one or more operands. Dart supports a variety of operators.

## Arithmetic Operators:

*   `+`  Addition
*   `-`  Subtraction
*   `*`  Multiplication
*   `/`  Division (returns double)
*   `~/` Integer division (returns int)
*   `%`  Modulo (remainder)

```dart
int a = 10, b = 3;
print(a + b); // 13
print(a - b); // 7
print(a * b); // 30
print(a / b); // 3.333...
print(a ~/ b); // 3
print(a % b); // 1
```

## Equality and Relational Operators:

*   `==` Equal to
*   `!=` Not equal to
*   `>`  Greater than
*   `<`  Less than
*   `>=` Greater than or equal to
*   `<=` Less than or equal to

```dart
int x = 5, y = 10;
print(x == y); // false
print(x != y); // true
print(x < y);  // true
```

## Type Test Operators:

*   `is`    True if the object has the specified type
*   `is!`   True if the object does not have the specified type
*   `as`    Typecast (use with caution)

```dart
num value = 10;
print(value is int); // true
print(value is! double); // true

// int myInt = value as int; // Typecast
```

## Assignment Operators:

*   `=`    Assign
*   `+=`   Add and assign
*   `-=`   Subtract and assign
*   `*=`   Multiply and assign
*   `/=`   Divide and assign

```dart
int num = 5;
num += 3; // num is now 8
num *= 2; // num is now 16
```

## Logical Operators:

*   `&&`  Logical AND
*   `||`  Logical OR
*   `!`   Logical NOT

```dart
bool isRaining = true;
bool hasUmbrella = false;

print(isRaining && hasUmbrella); // false
print(isRaining || hasUmbrella); // true
print(!isRaining); // false
```

## Conditional Operators:

*   `condition ? expr1 : expr2` (Ternary operator)
*   `expr1 ?? expr2` (If null operator)

```dart
int temperature = 20;
String weather = (temperature > 25) ? 'Hot' : 'Mild'; // weather is 'Mild'

String? name;
String displayName = name ?? 'Guest'; // displayName is 'Guest'
```

## Cascade Notation (`..`):

Allows you to perform a sequence of operations on the same object.

```dart
// var sb = StringBuffer();
// sb.write('Hello');
// sb.write(' ');
// sb.write('World');
// print(sb.toString()); // Hello World

========== Operators Examples ==========

## Examples:

Here are 10 examples demonstrating various operators in Dart:

1.  **Arithmetic Operators - Addition and Subtraction:**
    ```dart
    void main() {
      int x = 15;
      int y = 7;
      print('Sum: ${x + y}');       // Output: Sum: 22
      print('Difference: ${x - y}'); // Output: Difference: 8
    }
    ```

2.  **Arithmetic Operators - Multiplication and Division:**
    ```dart
    void main() {
      double a = 12.0;
      double b = 5.0;
      print('Product: ${a * b}');    // Output: Product: 60.0
      print('Division: ${a / b}');   // Output: Division: 2.4
    }
    ```

3.  **Integer Division and Modulo:**
    ```dart
    void main() {
      int num1 = 17;
      int num2 = 4;
      print('Integer Division: ${num1 ~/ num2}'); // Output: Integer Division: 4
      print('Modulo: ${num1 % num2}');         // Output: Modulo: 1
    }
    ```

4.  **Equality Operator (`==`):**
    ```dart
    void main() {
      String city1 = 'London';
      String city2 = 'london';
      String city3 = 'London';

      print(city1 == city2); // Output: false (case-sensitive)
      print(city1 == city3); // Output: true
    }
    ```

5.  **Relational Operators (`>` and `<=`):**
    ```dart
    void main() {
      int score1 = 85;
      int score2 = 90;
      print(score1 > score2);  // Output: false
      print(score1 <= score2); // Output: true
    }
    ```

6.  **Type Test Operator (`is`):**
    ```dart
    void main() {
      var myValue = 123;
      print(myValue is int);    // Output: true
      print(myValue is String); // Output: false
    }
    ```

7.  **Assignment Operators (`+=` and `*=`):**
    ```dart
    void main() {
      int points = 100;
      points += 50; // points = 100 + 50 = 150
      print('Points after addition: $points'); // Output: Points after addition: 150

      points *= 2; // points = 150 * 2 = 300
      print('Points after multiplication: $points'); // Output: Points after multiplication: 300
    }
    ```

8.  **Logical Operators (`&&` and `||`):**
    ```dart
    void main() {
      bool hasLicense = true;
      bool hasCar = false;

      print(hasLicense && hasCar); // Output: false (Both must be true)
      print(hasLicense || hasCar); // Output: true (At least one must be true)
    }
    ```

9.  **Conditional (Ternary) Operator (`? :`):**
    ```dart
    void main() {
      int age = 17;
      String status = (age >= 18) ? 'Adult' : 'Minor';
      print('Status: $status'); // Output: Status: Minor
    }
    ```

10. **Null-aware Operator (`??`):**
    ```dart
    void main() {
      String? userName;
      String displayName = userName ?? 'Guest User';
      print('Display Name: $displayName'); // Output: Display Name: Guest User

      userName = 'Alice';
      displayName = userName ?? 'Guest User';
      print('Display Name: $displayName'); // Output: Display Name: Alice
    }
    ```

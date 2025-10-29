# Flutter_Learning-Guide

## Table of Contents

1. [Introduction and Basics](#1-introduction-and-basics)
2. [Dart Pad](#dart-pad)
3. [Variables in Dart](#variables-in-dart)
4. [Built-in Types in Dart](#built-in-types-in-dart)
5. [Functions in Dart](#functions-in-dart)
6. [Operators in Dart](#operators-in-dart)
7. [Control Flow Statements in Dart](#control-flow-statements-in-dart)

## 1. Introduction and Basics

### What is Dart?

ChatGPT said:

Dart is a programming language developed by Google. It’s designed for building fast, cross-platform applications, especially for web, mobile, desktop, and server environments.

🧠 Overview

Type: Object-oriented, class-based language (like Java, C#, or TypeScript).

Syntax: Familiar to anyone who’s used C-style languages.

Developed by: Google (first released in 2011).

Primary use: Writing apps using the Flutter framework.

🚀 Key Features

Ahead-of-time (AOT) compilation: Produces fast, native machine code for mobile and desktop apps.

Just-in-time (JIT) compilation: Enables fast development cycles with hot reload (great for debugging and UI tweaks).

Null safety: Helps prevent null reference errors by design.

Asynchronous programming: Built-in support for async/await and streams.

Cross-platform: Write once, run on Android, iOS, web, Windows, macOS, and Linux.

🧩 Common Use Cases

Flutter apps — Dart is the only language used for Flutter development.

Web apps — Dart can compile to JavaScript for browser use.

Command-line tools — Dart supports scripting with the Dart SDK.

Server-side apps — Dart can be used with frameworks like shelf or dart_frog.
========== Dart Pad Overview ==========

## Dart Pad

ChatGPT said:

DartPad is an online playground for the Dart programming language — built and maintained by Google. It lets you write, run, and share Dart code instantly in your browser, without needing to install anything.

### Key Features:

💻 1. No Installation Needed

Runs entirely in your web browser — no setup required.

Great for learning, experimenting, or sharing Dart and Flutter code snippets.

⚡ 2. Live Code Execution

You can write, run, and see the output instantly.

For Flutter apps, it displays a live preview of the UI in an embedded emulator pane.

🧩 3. Supports Flutter & Pure Dart

Dart mode: For console apps or algorithm demos.

Flutter mode: Lets you build and test Flutter widgets (e.g., simple mobile UIs) directly in the browser.

🔁 4. Hot Reload / Fast Refresh

Similar to real Flutter development — quickly updates your running app when you edit code.

📤 5. Shareable Links

Every project can be saved and shared via a unique URL, making it perfect for demos, tutorials, and documentation.

🧠 6. Code Samples & Snippets

Comes with prebuilt examples for learning Dart and Flutter basics — like widgets, animations, async programming, etc.

🎨 7. Intelligent Code Editor

Provides syntax highlighting, autocompletion, error checking, and formatting.

Uses the same Dart Analysis Server as professional IDEs.

🔍 8. Embed Capability

You can embed DartPad examples into blogs, documentation, or tutorials (common on dart.dev
).

🧰 9. Integration with Flutter Docs

Official Flutter and Dart documentation uses DartPad to let readers run code directly in the browser.
### Getting Started:

1.  Visit [DartPad](https://dartpad.dev/).
2.  Write your Dart code in the editor.
3.  Click the "Run" button to execute your code.

========== Dart Pad Examples ==========

### Examples:

Here are some simple Dart examples you can try in DartPad:
1. Hello World
void main() {
  print('Hello, Dart!');
}


Output:

Hello, Dart!

2. Variables and Data Types
void main() {
  String name = 'Alice';
  int age = 25;
  double height = 5.6;
  print('$name is $age years old and $height feet tall.');
}


Output:

Alice is 25 years old and 5.6 feet tall.

3. If–Else Example
void main() {
  int score = 85;
  if (score >= 90) {
    print('Grade: A');
  } else if (score >= 80) {
    print('Grade: B');
  } else {
    print('Grade: C');
  }
}


Output:

Grade: B

4. For Loop
void main() {
  for (int i = 1; i <= 5; i++) {
    print('Number $i');
  }
}


Output:

Number 1
Number 2
Number 3
Number 4
Number 5

5. While Loop
void main() {
  int count = 3;
  while (count > 0) {
    print('Countdown: $count');
    count--;
  }
  print('Blast off!');
}


Output:

Countdown: 3
Countdown: 2
Countdown: 1
Blast off!

6. Function Example
int add(int a, int b) {
  return a + b;
}

void main() {
  print('Sum: ${add(5, 7)}');
}


Output:

Sum: 12

7. List (Array) Example
void main() {
  List<String> fruits = ['Apple', 'Banana', 'Cherry'];
  fruits.add('Mango');
  print(fruits);
}


Output:

[Apple, Banana, Cherry, Mango]

8. Map (Dictionary) Example
void main() {
  Map<String, int> ages = {'Alice': 25, 'Bob': 30, 'Charlie': 28};
  print('Bob is ${ages['Bob']} years old.');
}


Output:

Bob is 30 years old.

9. Class and Object Example
class Person {
  String name;
  int age;

  Person(this.name, this.age);

  void greet() {
    print('Hello, my name is $name and I am $age years old.');
  }
}

void main() {
  Person p1 = Person('Alice', 25);
  p1.greet();
}


Output:

Hello, my name is Alice and I am 25 years old.

10. Async & Await Example
Future<String> fetchData() async {
  await Future.delayed(Duration(seconds: 2)); // simulate delay
  return 'Data loaded!';
}

void main() async {
  print('Fetching data...');
  String result = await fetchData();
  print(result);
}


Output:

Fetching data...
Data loaded!

========== Variables Overview ==========

## Variables in Dart

Variables are used to store data in a program. In Dart, you can declare variables using the `var`, `final`, `const`, or by explicitly specifying the data type.

### Declaring Variables:

*   **`var`:**  A general-purpose way to declare a variable. The type is inferred from the initial value.

    ```dart
    var name = 'Alice'; // String
    var age = 30;    // int
    ```

*   **`final`:** A variable that can only be set once. Its value cannot be changed after initialization.

    ```dart
    final PI = 3.14159; // PI is a constant at runtime
    ```

*   **`const`:** A compile-time constant. The value must be known at compile time.

    ```dart
    const speedOfLight = 299792458; // Known at compile time
    ```

*   **Explicit Type:**  Declare variables with their specific data type.

    ```dart
    String city = 'New York';
    int population = 8000000;
    double temperature = 25.5;
    bool isActive = true;
    ```

### Null Safety:

Dart has null safety, meaning variables cannot be null unless explicitly declared as nullable using `?`.

```dart
String? middleName; // Can be null
String firstName = 'John'; // Cannot be null
```

========== Variables Examples ==========

### Examples:

Here are 10 examples demonstrating variable declaration and usage in Dart:

1.  **Declaring with `var` (String):**
    ```dart
    void main() {
      var greeting = 'Hello, Dart!';
      print(greeting);
    }
    ```

2.  **Declaring with `var` (int):**
    ```dart
    void main() {
      var quantity = 100;
      print('Quantity: $quantity');
    }
    ```

3.  **Declaring with `var` (double):**
    ```dart
    void main() {
      var price = 29.99;
      print('Price: \$${price}');
    }
    ```

4.  **Using `final` for a runtime constant:**
    ```dart
    void main() {
      final String website = 'example.com';
      // website = 'newexample.com'; // This would cause a compile-time error
      print('Website: $website');
    }
    ```

5.  **Using `const` for a compile-time constant:**
    ```dart
    void main() {
      const int maxAttempts = 5;
      // maxAttempts = 10; // This would cause a compile-time error
      print('Maximum attempts: $maxAttempts');
    }
    ```

6.  **Explicit `String` type declaration:**
    ```dart
    void main() {
      String productName = 'Dart Board';
      print('Product: $productName');
    }
    ```

7.  **Explicit `int` type declaration:**
    ```dart
    void main() {
      int userId = 12345;
      print('User ID: $userId');
    }
    ```

8.  **Explicit `bool` type declaration:**
    ```dart
    void main() {
      bool isAvailable = true;
      print('Available: $isAvailable');
    }
    ```

9.  **Nullable String variable:**
    ```dart
    void main() {
      String? customerName; // Can be null
      print('Customer Name: ${customerName ?? 'N/A'}');

      customerName = 'Jane Doe';
      print('Customer Name: ${customerName}');
    }
    ```

10. **Reassigning a `var` variable:**
    ```dart
    void main() {
      var counter = 0;
      print('Initial counter: $counter');
      counter = 5;
      print('New counter: $counter');
    }
    ```

========== Built-in Types Overview ==========

## Built-in Types in Dart

Dart comes with a set of built-in types to handle various kinds of data.

### Numeric Types:

*   **`int`:** Integer numbers (non-decimal).

    ```dart
    int count = 10;
    ```

*   **`double`:** Floating-point numbers (decimal).

    ```dart
    double price = 19.99;
    ```

### Strings:

*   **`String`:**  A sequence of characters, enclosed in single or double quotes.

    ```dart
    String message = 'Hello, Dart!';
    String greeting = "Welcome";
    ```

### Booleans:

*   **`bool`:** Represents true or false values.

    ```dart
    bool isLoggedIn = true;
    bool hasError = false;
    ```

### Lists:

*   **`List`:** An ordered collection of values (similar to arrays in other languages).

    ```dart
    List<String> fruits = ['apple', 'banana', 'orange'];
    List<int> numbers = [1, 2, 3, 4, 5];
    ```

### Sets:

*   **`Set`:** An unordered collection of unique values.

    ```dart
    Set<String> uniqueColors = {'red', 'green', 'blue'};
    ```

### Maps:

*   **`Map`:** A collection of key-value pairs.

    ```dart
    Map<String, String> user = {'name': 'Alice', 'age': '30'};
    Map<String, int> scores = {'Math': 90, 'Science': 85};
    ```

### Runes:

*   **`Runes`:** Represent Unicode code points in a string.

    ```dart
    Runes input = Runes('\u{1f600}'); // Emoticon
    ```

### Symbols:

*   **`Symbol`:** Represents an operator or identifier declared in a Dart program.

    ```dart
    Symbol libraryName = #mylibrary;
    ```

========== Built-in Types Examples ==========

### Examples:

Here are 10 examples demonstrating Dart's built-in types:

1.  **Integer (`int`):**
    ```dart
    void main() {
      int quantity = 15;
      print('Quantity: $quantity');
    }
    ```

2.  **Double (`double`):**
    ```dart
    void main() {
      double temperature = 23.7;
      print('Temperature: ${temperature}°C');
    }
    ```

3.  **String (`String`):**
    ```dart
    void main() {
      String productName = 'Dart's Ultimate Guide';
      print('Product: $productName');
    }
    ```

4.  **Boolean (`bool`):**
    ```dart
    void main() {
      bool hasDiscount = true;
      print('Has Discount: $hasDiscount');
    }
    ```

5.  **List of Strings (`List<String>`):**
    ```dart
    void main() {
      List<String> colors = ['Red', 'Green', 'Blue'];
      print('First color: ${colors[0]}');
    }
    ```

6.  **List of Integers (`List<int>`):**
    ```dart
    void main() {
      List<int> primeNumbers = [2, 3, 5, 7, 11];
      print('Prime numbers: $primeNumbers');
    }
    ```

7.  **Set (`Set<String>`):**
    ```dart
    void main() {
      Set<String> uniqueItems = {'Pen', 'Book', 'Pen'}; // 'Pen' appears only once
      print('Unique items: $uniqueItems');
    }
    ```

8.  **Map (`Map<String, double>`):**
    ```dart
    void main() {
      Map<String, double> productPrices = {
        'Laptop': 1200.00,
        'Mouse': 25.50
      };
      print('Laptop price: \$${productPrices['Laptop']}');
    }
    ```

9.  **Runes (for Unicode characters):**
    ```dart
    void main() {
      String smiley = String.fromCharCodes(Runes('\u{1f603}'));
      print('Smiley: $smiley');
    }
    ```

10. **Dynamic type (flexibility):**
    ```dart
    void main() {
      dynamic myVariable = 'Hello';
      print('Value: $myVariable, Type: ${myVariable.runtimeType}');

      myVariable = 123;
      print('Value: $myVariable, Type: ${myVariable.runtimeType}');
    }
    ```

========== Functions Overview ==========

## Functions in Dart

Functions are blocks of code that perform a specific task. They help organize code, make it reusable, and improve readability.

### Defining Functions:

Dart functions can be defined with or without return types and parameters.

### Basic Function:

```dart
void greet() {
  print('Hello!');
}

// Calling the function
greet();
```

### Function with Parameters:

```dart
void greetUser(String name) {
  print('Hello, $name!');
}

greetUser('Alice');
```

### Function with Return Value:

```dart
int add(int a, int b) {
  return a + b;
}

int result = add(5, 3); // result will be 8
```

### Arrow Functions (Short-hand Syntax):

For functions that contain only a single expression, you can use arrow syntax (`=>`).

```dart
int multiply(int a, int b) => a * b;

int product = multiply(4, 5); // product will be 20
```

### Optional Parameters:

Dart supports optional positional and named parameters.

### Optional Positional Parameters:

Enclosed in `[]`.

```dart
void sayHello(String name, [String? city]) {
  if (city != null) {
    print('Hello $name from $city!');
  } else {
    print('Hello $name!');
  }
}

sayHello('Bob');
sayHello('Charlie', 'London');
```

### Optional Named Parameters:

Enclosed in `{}`.

```dart
void describe({String? name, int? age}) {
  print('Name: $name, Age: $age');
}

describe(name: 'David', age: 25);
describe(age: 40);
```

### `main` Function:

The `main` function is the entry point for every Dart program.

```dart
void main() {
  print('This is the entry point of the program.');
}
```

========== Functions Examples ==========

### Examples:

Here are 10 examples demonstrating various aspects of functions in Dart:

1.  **Simple function with no arguments or return value:**
    ```dart
    void main() {
      sayGreeting();
    }

    void sayGreeting() {
      print('Hello from the function!');
    }
    ```

2.  **Function with a single required parameter:**
    ```dart
    void main() {
      printMessage('Dart is fun.');
    }

    void printMessage(String message) {
      print(message);
    }
    ```

3.  **Function with multiple required parameters and a return value:**
    ```dart
    void main() {
      int sum = calculateSum(10, 20);
      print('The sum is: $sum');
    }

    int calculateSum(int num1, int num2) {
      return num1 + num2;
    }
    ```

4.  **Arrow function for concise expression:**
    ```dart
    void main() {
      print(square(7));
    }

    int square(int number) => number * number;
    ```

5.  **Function with an optional positional parameter:**
    ```dart
    void main() {
      displayInfo('John');
      displayInfo('Jane', 'New York');
    }

    void displayInfo(String name, [String? city]) {
      String info = 'Name: $name';
      if (city != null) {
        info += ', City: $city';
      }
      print(info);
    }
    ```

6.  **Function with optional named parameters:**
    ```dart
    void main() {
      configureUser(username: 'admin', isActive: true);
      configureUser(isActive: false);
    }

    void configureUser({String? username, bool isActive = false}) {
      print('User: ${username ?? 'Guest'}, Active: $isActive');
    }
    ```

7.  **Function with a default parameter value (positional):**
    ```dart
    void main() {
      greetPerson('Mike');
      greetPerson('Sara', 'Good evening');
    }

    void greetPerson(String name, [String salutation = 'Hello']) {
      print('$salutation, $name!');
    }
    ```

8.  **Function returning a `double`:**
    ```dart
    void main() {
      double area = calculateCircleArea(5.0);
      print('Circle area: ${area.toStringAsFixed(2)}');
    }

    double calculateCircleArea(double radius) {
      return 3.14159 * radius * radius;
    }
    ```

9.  **Function taking another function as an argument (callback):**
    ```dart
    void main() {
      executeOperation(5, 3, addNumbers);
      executeOperation(5, 3, subtractNumbers);
    }

    void executeOperation(int a, int b, Function operation) {
      print(operation(a, b));
    }

    int addNumbers(int x, int y) => x + y;
    int subtractNumbers(int x, int y) => x - y;
    ```

10. **Anonymous function (lambda):**
    ```dart
    void main() {
      List<int> numbers = [1, 2, 3, 4, 5];
      numbers.forEach((number) {
        print('Number: $number');
      });
    }
    ```

========== Operators Overview ==========

## Operators in Dart

Operators are special symbols that perform operations on one or more operands. Dart supports a variety of operators.

### Arithmetic Operators:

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

### Equality and Relational Operators:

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

### Type Test Operators:

*   `is`    True if the object has the specified type
*   `is!`   True if the object does not have the specified type
*   `as`    Typecast (use with caution)

```dart
num value = 10;
print(value is int); // true
print(value is! double); // true

// int myInt = value as int; // Typecast
```

### Assignment Operators:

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

### Logical Operators:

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

### Conditional Operators:

*   `condition ? expr1 : expr2` (Ternary operator)
*   `expr1 ?? expr2` (If null operator)

```dart
int temperature = 20;
String weather = (temperature > 25) ? 'Hot' : 'Mild'; // weather is 'Mild'

String? name;
String displayName = name ?? 'Guest'; // displayName is 'Guest'
```

### Cascade Notation (`..`):

Allows you to perform a sequence of operations on the same object.

```dart
// var sb = StringBuffer();
// sb.write('Hello');
// sb.write(' ');
// sb.write('World');
// print(sb.toString()); // Hello World

========== Operators Examples ==========

### Examples:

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

========== Control Flow Statements Overview ==========

## Control Flow Statements in Dart

Control flow statements determine the order in which statements are executed. Dart provides several constructs for this purpose.

### Conditional Statements:

#### `if`, `else if`, `else`:

Executes different blocks of code based on a condition.

```dart
int temperature = 25;

if (temperature > 30) {
  print('It's hot!');
} else if (temperature > 20) {
  print('It's warm.');
} else {
  print('It's cold.');
}
```

#### `switch`:

Compares a value against a series of case values.

```dart
String command = 'OPEN';

switch (command) {
  case 'OPEN':
    print('Opening...');
    break;
  case 'CLOSE':
    print('Closing...');
    break;
  default:
    print('Unknown command.');
}
```

## Looping Statements:

### `for` loop:

Repeats a block of code a specified number of times.

```dart
for (int i = 0; i < 5; i++) {
  print(i);
}

// For-in loop for collections:
List<String> fruits = ['apple', 'banana', 'cherry'];
for (String fruit in fruits) {
  print(fruit);
}
```

### `while` loop:

Repeats a block of code as long as a condition is true.

```dart
int count = 0;
while (count < 3) {
  print('Count: $count');
  count++;
}
```

### `do-while` loop:

Similar to `while`, but the block is executed at least once before the condition is checked.

```dart
int i = 0;
do {
  print('Iteration: $i');
  i++;
} while (i < 0); // This will still print "Iteration: 0" once
```

## Break and Continue:

*   **`break`:** Terminates the innermost loop or `switch` statement.
*   **`continue`:** Skips the rest of the current loop iteration and proceeds to the next.

```dart
for (int i = 0; i < 5; i++) {
  if (i == 2) {
    continue; // Skips printing 2
  }
  if (i == 4) {
    break; // Stops the loop at 3
  }
  print(i);
}
// Output: 0, 1, 3
```

========== Control Flow Statements Examples ==========

### Examples:

Here are 10 examples demonstrating various control flow statements in Dart:

1.  **Simple `if-else` statement:**
    ```dart
    void main() {
      int hour = 14;
      if (hour < 12) {
        print('Good morning!');
      } else {
        print('Good afternoon!');
      }
    }
    ```

2.  **`if-else if-else` chain:**
    ```dart
    void main() {
      int grade = 75;
      if (grade >= 90) {
        print('Grade: A');
      } else if (grade >= 80) {
        print('Grade: B');
      } else if (grade >= 70) {
        print('Grade: C');
      } else {
        print('Grade: F');
      }
    }
    ```

3.  **`switch` statement with different cases:**
    ```dart
    void main() {
      String day = 'Monday';
      switch (day) {
        case 'Monday':
          print('Start of the week.');
          break;
        case 'Friday':
          print('End of the work week.');
          break;
        default:
          print('Mid-week or weekend.');
      }
    }
    ```

4.  **Basic `for` loop:**
    ```dart
    void main() {
      for (int i = 1; i <= 5; i++) {
        print('Count: $i');
      }
    }
    ```

5.  **`for-in` loop for iterating over a list:**
    ```dart
    void main() {
      List<String> planets = ['Earth', 'Mars', 'Jupiter'];
      for (String planet in planets) {
        print('Planet: $planet');
      }
    }
    ```

6.  **Basic `while` loop:**
    ```dart
    void main() {
      int countdown = 3;
      while (countdown > 0) {
        print('Countdown: $countdown');
        countdown--;
      }
      print('Blast off!');
    }
    ```

7.  **`do-while` loop (guaranteed at least one execution):**
    ```dart
    void main() {
      int x = 0;
      do {
        print('Do-While iteration: $x');
        x++;
      } while (x < 0);
    }
    ```

8.  **`break` statement in a `for` loop:**
    ```dart
    void main() {
      for (int i = 0; i < 10; i++) {
        if (i == 5) {
          print('Breaking loop at $i');
          break; // Exit the loop
        }
        print(i);
      }
    }
    ```

9.  **`continue` statement in a `for` loop:**
    ```dart
    void main() {
      for (int i = 0; i < 5; i++) {
        if (i == 2) {
          print('Skipping iteration $i');
          continue; // Skip the rest of this iteration
        }
        print('Processing: $i');
      }
    }
    ```

10. **Nested loops with `break` (labeled break):**
    ```dart
    void main() {
      outerLoop: for (int i = 1; i <= 3; i++) {
        for (int j = 1; j <= 3; j++) {
          if (i == 2 && j == 2) {
            print('Breaking from outer loop');
            break outerLoop;
          }
          print('i: $i, j: $j');
        }
      }
    }
    ```

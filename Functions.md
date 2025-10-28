# Functions in Dart

Functions are blocks of code that perform a specific task. They help organize code, make it reusable, and improve readability.

## Defining Functions:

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

## Arrow Functions (Short-hand Syntax):

For functions that contain only a single expression, you can use arrow syntax (`=>`).

```dart
int multiply(int a, int b) => a * b;

int product = multiply(4, 5); // product will be 20
```

## Optional Parameters:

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

## `main` Function:

The `main` function is the entry point for every Dart program.

```dart
void main() {
  print('This is the entry point of the program.');
}

========== Functions Examples ==========

## Examples:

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

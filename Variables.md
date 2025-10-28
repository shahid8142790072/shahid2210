# Variables in Dart

Variables are used to store data in a program. In Dart, you can declare variables using the `var`, `final`, `const`, or by explicitly specifying the data type.

## Declaring Variables:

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

## Null Safety:

Dart has null safety, meaning variables cannot be null unless explicitly declared as nullable using `?`.

```dart
String? middleName; // Can be null
String firstName = 'John'; // Cannot be null
```

========== Variables Examples ==========

## Examples:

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

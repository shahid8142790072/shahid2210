# Dart Pad

DartPad is an online editor where you can experiment with Dart code without downloading anything. It's a great way to try out Dart features and share code snippets.

## Key Features:

*   **Online Editor:** Write and run Dart code directly in your browser.
*   **Instant Feedback:** See the output of your code in real-time.
*   **Shareable Snippets:** Easily share your Dart code with others.
*   **Package Support:** Experiment with popular Dart packages.

## Getting Started:

1.  Visit [DartPad](https://dartpad.dev/).
2.  Write your Dart code in the editor.
3.  Click the "Run" button to execute your code.

========== Dart Pad Examples ==========

## Examples:

Here are some simple Dart examples you can try in DartPad:

1.  **Hello World:**
    ```dart
    void main() {
      print('Hello, World!');
    }
    ```

2.  **Basic Variable Declaration:**
    ```dart
    void main() {
      var name = 'Dart';
      print('Learning $name');
    }
    ```

3.  **Simple Function:**
    ```dart
    void main() {
      greet('Alice');
    }

    void greet(String name) {
      print('Greetings, $name!');
    }
    ```

4.  **List Example:**
    ```dart
    void main() {
      List<String> fruits = ['apple', 'banana', 'cherry'];
      for (var fruit in fruits) {
        print(fruit);
      }
    }
    ```

5.  **Map Example:**
    ```dart
    void main() {
      Map<String, int> scores = {'Math': 95, 'Science': 88};
      print(scores['Math']);
    }
    ```

6.  **Conditional Statement:**
    ```dart
    void main() {
      int age = 20;
      if (age >= 18) {
        print('Eligible to vote');
      } else {
        print('Not eligible to vote');
      }
    }
    ```

7.  **Looping with `for`:**
    ```dart
    void main() {
      for (int i = 0; i < 3; i++) {
        print('Loop #$i');
      }
    }
    ```

8.  **String Interpolation:**
    ```dart
    void main() {
      String item = 'Laptop';
      double price = 1200.50;
      print('The $item costs \$${price.toStringAsFixed(2)}.');
    }
    ```

9.  **Basic Arithmetic:**
    ```dart
    void main() {
      int a = 10;
      int b = 4;
      print('Sum: ${a + b}');
      print('Difference: ${a - b}');
      print('Product: ${a * b}');
      print('Quotient: ${a / b}');
    }
    ```

10. **Null Safety Example:**
    ```dart
    void main() {
      String? nullableName;
      String nonNullableName = 'Sarah';

      print(nullableName ?? 'No name provided');
      print(nonNullableName);
    }
    ```

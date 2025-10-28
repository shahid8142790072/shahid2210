# Built-in Types in Dart

Dart comes with a set of built-in types to handle various kinds of data.

## Numeric Types:

*   **`int`:** Integer numbers (non-decimal).

    ```dart
    int count = 10;
    ```

*   **`double`:** Floating-point numbers (decimal).

    ```dart
    double price = 19.99;
    ```

## Strings:

*   **`String`:**  A sequence of characters, enclosed in single or double quotes.

    ```dart
    String message = 'Hello, Dart!';
    String greeting = "Welcome";
    ```

## Booleans:

*   **`bool`:** Represents true or false values.

    ```dart
    bool isLoggedIn = true;
    bool hasError = false;
    ```

## Lists:

*   **`List`:** An ordered collection of values (similar to arrays in other languages).

    ```dart
    List<String> fruits = ['apple', 'banana', 'orange'];
    List<int> numbers = [1, 2, 3, 4, 5];
    ```

## Sets:

*   **`Set`:** An unordered collection of unique values.

    ```dart
    Set<String> uniqueColors = {'red', 'green', 'blue'};
    ```

## Maps:

*   **`Map`:** A collection of key-value pairs.

    ```dart
    Map<String, String> user = {'name': 'Alice', 'age': '30'};
    Map<String, int> scores = {'Math': 90, 'Science': 85};
    ```

## Runes:

*   **`Runes`:** Represent Unicode code points in a string.

    ```dart
    Runes input = Runes('\u{1f600}'); // Emoticon
    ```

## Symbols:

*   **`Symbol`:** Represents an operator or identifier declared in a Dart program.

    ```dart
    Symbol libraryName = #mylibrary;
    ```

========== Built-in Types Examples ==========

## Examples:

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

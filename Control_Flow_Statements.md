# Control Flow Statements in Dart

Control flow statements determine the order in which statements are executed. Dart provides several constructs for this purpose.

## Conditional Statements:

### `if`, `else if`, `else`:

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

### `switch`:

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

## Examples:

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

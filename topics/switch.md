# Switch Statement in Dart

The `switch` statement evaluates an expression and executes the corresponding `case` block that matches the value. It is an alternative to multiple `if-else` statements.

### Example

```dart
void main() {
  String grade = 'B';

  switch (grade) {
    case 'A':
      print("Excellent!");
      break;
    case 'B':
      print("Good!");
      break;
    case 'C':
      print("Fair!");
      break;
    default:
      print("Invalid Grade");
  }
}
```

### Explanation
- The variable `grade` is evaluated.
- Since `grade` is `'B'`, the code jumps to `case 'B'` and prints "Good!".
- The `break` keyword stops the switch block from continuing to the next cases.
- The `default` block executes if no case matches.

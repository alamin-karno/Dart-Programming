# If / Else in Dart

The `if-else` statement is used to execute a block of code based on a condition. If the condition is true, the `if` block executes. Otherwise, the `else` block executes.

### Example

```dart
void main() {
  int age = 18;

  if (age >= 18) {
    print("You are eligible to vote.");
  } else {
    print("You are not eligible to vote.");
  }
}
```

### Explanation
- The condition `age >= 18` is evaluated.
- Since `age` is `18`, the condition is `true`, and it prints "You are eligible to vote."

### If-Else If-Else
You can check multiple conditions using `else if`.

```dart
void main() {
  int marks = 75;

  if (marks >= 80) {
    print("Grade A");
  } else if (marks >= 60) {
    print("Grade B");
  } else {
    print("Grade C");
  }
}
```

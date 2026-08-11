# Loops in Dart

Loops are used to execute a block of code repeatedly as long as a condition is met. Dart supports `for`, `while`, and `do-while` loops.

### For Loop

The `for` loop is used when you know exactly how many times you want to loop.

```dart
void main() {
  for (int i = 1; i <= 5; i++) {
    print("Iteration $i");
  }
}
```

### While Loop

The `while` loop executes a block of code as long as the condition evaluates to `true`.

```dart
void main() {
  int i = 1;
  while (i <= 3) {
    print("While Loop: $i");
    i++;
  }
}
```

### Do-While Loop

The `do-while` loop executes the code block at least once, and then repeats as long as the condition is `true`.

```dart
void main() {
  int i = 1;
  do {
    print("Do-While Loop: $i");
    i++;
  } while (i <= 3);
}
```

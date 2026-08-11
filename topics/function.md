# Function in Dart

A function is a block of code that performs a specific task. Functions help in code reusability.

### Basic Function

```dart
// Function definition
void greet() {
  print("Hello, Welcome to Dart!");
}

void main() {
  // Function call
  greet();
}
```

### Function with Parameters

You can pass data to functions using parameters.

```dart
void addNumbers(int a, int b) {
  int sum = a + b;
  print("Sum is $sum");
}

void main() {
  addNumbers(10, 20); // Sum is 30
}
```

### Function with Return Value

Functions can also return values using the `return` keyword.

```dart
int multiply(int a, int b) {
  return a * b;
}

void main() {
  int result = multiply(5, 4);
  print("Result: $result"); // Result: 20
}
```

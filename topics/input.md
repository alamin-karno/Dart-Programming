# Input in Dart

In Dart, you can take user input from the console using the `stdin.readLineSync()` method provided by the `dart:io` library.

### Example

```dart
import 'dart:io';

void main() {
  print("Enter your name:");

  // Reading input
  String? name = stdin.readLineSync();

  print("Hello, $name! Welcome to Dart Programming.");
}
```

### Explanation
- `import 'dart:io';`: Imports the required library for input and output.
- `stdin.readLineSync()`: Reads a line of input from the console. It returns a nullable string `String?`.

# Queue in Dart

A `Queue` is a collection that can be manipulated at both ends. You can add or remove elements from the beginning or the end of the queue. Queues are useful when you want to process data in a First-In-First-Out (FIFO) manner.

You must import the `dart:collection` library to use `Queue`.

### Example

```dart
import 'dart:collection';

void main() {
  Queue<String> queue = Queue<String>();

  queue.add("Apple");
  queue.add("Banana");
  queue.add("Mango");

  print(queue);
}
```

### Adding and Removing Elements

```dart
import 'dart:collection';

void main() {
  Queue<int> numbers = Queue<int>();

  numbers.addAll([10, 20, 30]); // Add multiple elements
  print(numbers);

  numbers.addFirst(5); // Add at the beginning
  numbers.addLast(40); // Add at the end
  print(numbers);

  numbers.removeFirst(); // Remove from the beginning
  numbers.removeLast(); // Remove from the end
  print(numbers);
}
```

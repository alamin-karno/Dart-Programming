# Map in Dart

A `Map` is an unordered collection of key-value pairs. Each key in a map must be unique.

### Creating a Map

```dart
void main() {
  Map<String, String> capitals = {
    'Bangladesh': 'Dhaka',
    'India': 'New Delhi',
    'USA': 'Washington D.C.'
  };

  print(capitals);
}
```

### Accessing Values

You can access values using their corresponding keys.

```dart
void main() {
  Map<String, String> capitals = {
    'Bangladesh': 'Dhaka',
    'India': 'New Delhi'
  };

  print(capitals['Bangladesh']); // Dhaka
}
```

### Adding and Modifying Map Entries

```dart
void main() {
  Map<String, String> capitals = {'Bangladesh': 'Dhaka'};

  capitals['Japan'] = 'Tokyo'; // Adds new entry
  print(capitals);

  capitals['Bangladesh'] = 'Chittagong'; // Modifies existing entry
  print(capitals);
}
```

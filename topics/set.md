# Set in Dart

A `Set` is an unordered collection of unique items. Unlike a list, a set cannot contain duplicate values.

### Creating a Set

```dart
void main() {
  Set<String> uniqueFruits = {"Apple", "Banana", "Mango"};
  print(uniqueFruits);
}
```

### Adding and Removing Elements

```dart
void main() {
  Set<String> uniqueFruits = {"Apple", "Banana"};

  uniqueFruits.add("Orange"); // Adding an element
  print(uniqueFruits);

  uniqueFruits.add("Apple"); // Adding duplicate does nothing
  print(uniqueFruits);

  uniqueFruits.remove("Banana"); // Removing an element
  print(uniqueFruits);
}
```

### Checking for Element Existence

You can use the `contains` method to check if a specific element exists in the set.

```dart
void main() {
  Set<int> numbers = {10, 20, 30};

  print(numbers.contains(20)); // true
  print(numbers.contains(40)); // false
}
```

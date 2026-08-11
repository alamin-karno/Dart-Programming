# List in Dart

In Dart, an array is a `List` object. A list is an ordered collection of items.

### Creating a List

You can create a List using square brackets `[]`.

```dart
void main() {
  List<String> fruits = ["Apple", "Banana", "Mango"];
  print(fruits);
}
```

### Accessing List Items

List items are indexed starting from `0`.

```dart
void main() {
  List<String> fruits = ["Apple", "Banana", "Mango"];
  print(fruits[0]); // Apple
  print(fruits[1]); // Banana
}
```

### Adding and Removing Items

```dart
void main() {
  List<String> fruits = ["Apple", "Banana"];

  fruits.add("Orange"); // Adds Orange
  print(fruits);

  fruits.remove("Banana"); // Removes Banana
  print(fruits);
}
```

# ডার্টে List (List in Dart)

ডার্টে, একটি অ্যারে (array) হলো একটি `List` অবজেক্ট। লিস্ট হলো আইটেমগুলোর একটি ক্রমবদ্ধ সংগ্রহ (ordered collection)।

### লিস্ট তৈরি করা

আপনি স্কয়ার ব্র্যাকেট `[]` ব্যবহার করে একটি লিস্ট তৈরি করতে পারেন।

```dart
void main() {
  List<String> fruits = ["Apple", "Banana", "Mango"];
  print(fruits);
}
```

### লিস্টের আইটেম অ্যাক্সেস করা

লিস্টের আইটেমগুলোর ইনডেক্স `0` থেকে শুরু হয়।

```dart
void main() {
  List<String> fruits = ["Apple", "Banana", "Mango"];
  print(fruits[0]); // Apple
  print(fruits[1]); // Banana
}
```

### আইটেম যুক্ত এবং রিমুভ করা

```dart
void main() {
  List<String> fruits = ["Apple", "Banana"];

  fruits.add("Orange"); // Orange যোগ করে
  print(fruits);

  fruits.remove("Banana"); // Banana সরিয়ে দেয়
  print(fruits);
}
```

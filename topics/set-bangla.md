# ডার্টে Set (Set in Dart)

একটি `Set` হলো ইউনিক (অদ্বিতীয়) আইটেমগুলোর একটি আনঅর্ডারড সংগ্রহ। লিস্টের বিপরীতে, একটি সেটে ডুপ্লিকেট (একই) মান থাকতে পারে না।

### Set তৈরি করা

```dart
void main() {
  Set<String> uniqueFruits = {"Apple", "Banana", "Mango"};
  print(uniqueFruits);
}
```

### উপাদান যুক্ত এবং রিমুভ করা

```dart
void main() {
  Set<String> uniqueFruits = {"Apple", "Banana"};

  uniqueFruits.add("Orange"); // একটি উপাদান যুক্ত করে
  print(uniqueFruits);

  uniqueFruits.add("Apple"); // ডুপ্লিকেট যুক্ত করলে কোনো পরিবর্তন হয় না
  print(uniqueFruits);

  uniqueFruits.remove("Banana"); // একটি উপাদান সরিয়ে দেয়
  print(uniqueFruits);
}
```

### উপাদানের অস্তিত্ব যাচাই করা

সেটে নির্দিষ্ট কোনো উপাদান আছে কিনা তা যাচাই করতে আপনি `contains` মেথড ব্যবহার করতে পারেন।

```dart
void main() {
  Set<int> numbers = {10, 20, 30};

  print(numbers.contains(20)); // true
  print(numbers.contains(40)); // false
}
```

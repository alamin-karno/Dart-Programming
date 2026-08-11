# ডার্টে Queue (Queue in Dart)

একটি `Queue` হলো এমন একটি সংগ্রহ যা উভয় প্রান্তেই পরিচালনা করা যায়। আপনি কিউ এর শুরুতে বা শেষে উপাদান যোগ বা অপসারণ করতে পারেন। ফার্স্ট-ইন-ফার্স্ট-আউট (FIFO) পদ্ধতিতে ডেটা প্রসেস করতে চাইলে কিউ খুব উপকারী।

`Queue` ব্যবহার করতে আপনাকে অবশ্যই `dart:collection` লাইব্রেরি ইমপোর্ট করতে হবে।

### উদাহরণ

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

### উপাদান যুক্ত এবং রিমুভ করা

```dart
import 'dart:collection';

void main() {
  Queue<int> numbers = Queue<int>();

  numbers.addAll([10, 20, 30]); // একাধিক উপাদান যুক্ত করে
  print(numbers);

  numbers.addFirst(5); // শুরুতে যুক্ত করে
  numbers.addLast(40); // শেষে যুক্ত করে
  print(numbers);

  numbers.removeFirst(); // শুরু থেকে সরিয়ে দেয়
  numbers.removeLast(); // শেষ থেকে সরিয়ে দেয়
  print(numbers);
}
```

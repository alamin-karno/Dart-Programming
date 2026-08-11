# ডার্টে Function (Function in Dart)

একটি ফাংশন (Function) হলো কোডের একটি ব্লক যা নির্দিষ্ট কোনো কাজ সম্পাদন করে। ফাংশন কোড পুনরায় ব্যবহারযোগ্য (reusability) করতে সাহায্য করে।

### বেসিক ফাংশন

```dart
// ফাংশন ডিক্লেয়ারেশন
void greet() {
  print("হ্যালো, ডার্টে স্বাগতম!");
}

void main() {
  // ফাংশন কল করা
  greet();
}
```

### প্যারামিটার সহ ফাংশন

আপনি প্যারামিটার ব্যবহার করে ফাংশনে ডেটা পাঠাতে পারেন।

```dart
void addNumbers(int a, int b) {
  int sum = a + b;
  print("যোগফল হলো $sum");
}

void main() {
  addNumbers(10, 20); // যোগফল হলো 30
}
```

### রিটার্ন ভ্যালু সহ ফাংশন

ফাংশনগুলো `return` কীওয়ার্ড ব্যবহার করে মান (values) রিটার্ন করতে পারে।

```dart
int multiply(int a, int b) {
  return a * b;
}

void main() {
  int result = multiply(5, 4);
  print("ফলাফল: $result"); // ফলাফল: 20
}
```

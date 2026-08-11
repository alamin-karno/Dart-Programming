# ডার্টে ইনপুট (Input in Dart)

ডার্টে (Dart), আপনি `dart:io` লাইব্রেরি দ্বারা প্রদত্ত `stdin.readLineSync()` মেথড ব্যবহার করে কনসোল থেকে ইউজার ইনপুট নিতে পারেন।

### উদাহরণ

```dart
import 'dart:io';

void main() {
  print("আপনার নাম লিখুন:");

  // ইনপুট পড়া
  String? name = stdin.readLineSync();

  print("হ্যালো, $name! ডার্ট প্রোগ্রামিংয়ে আপনাকে স্বাগতম।");
}
```

### ব্যাখ্যা
- `import 'dart:io';`: ইনপুট এবং আউটপুটের জন্য প্রয়োজনীয় লাইব্রেরি ইমপোর্ট করে।
- `stdin.readLineSync()`: কনসোল থেকে ইনপুট এর একটি লাইন পড়ে। এটি একটি নালেবল স্ট্রিং (nullable string) `String?` রিটার্ন করে।

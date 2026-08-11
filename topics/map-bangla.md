# ডার্টে Map (Map in Dart)

একটি `Map` হলো কি-ভ্যালু পেয়ার (key-value pairs) এর একটি আনঅর্ডারড সংগ্রহ। ম্যাপে প্রতিটি কি (key) অবশ্যই ইউনিক (অদ্বিতীয়) হতে হবে।

### Map তৈরি করা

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

### মান (Values) অ্যাক্সেস করা

আপনি সংশ্লিষ্ট কি (key) ব্যবহার করে মান (values) অ্যাক্সেস করতে পারেন।

```dart
void main() {
  Map<String, String> capitals = {
    'Bangladesh': 'Dhaka',
    'India': 'New Delhi'
  };

  print(capitals['Bangladesh']); // Dhaka
}
```

### Map এন্ট্রি যুক্ত এবং পরিবর্তন করা

```dart
void main() {
  Map<String, String> capitals = {'Bangladesh': 'Dhaka'};

  capitals['Japan'] = 'Tokyo'; // নতুন এন্ট্রি যুক্ত করে
  print(capitals);

  capitals['Bangladesh'] = 'Chittagong'; // বিদ্যমান এন্ট্রি পরিবর্তন করে
  print(capitals);
}
```

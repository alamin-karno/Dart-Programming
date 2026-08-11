# ডার্টে Class (Class in Dart)

ডার্ট একটি অবজেক্ট-ওরিয়েন্টেড প্রোগ্রামিং (OOP) ভাষা, এবং ডার্টের সবকিছুই এক একটি অবজেক্ট। একটি `class` হলো অবজেক্ট তৈরি করার একটি ব্লুপ্রিন্ট (নকশা)। এটি প্রপার্টি (ভেরিয়েবল) এবং মেথড (ফাংশন) সংজ্ঞায়িত করে যা ক্লাসের একটি অবজেক্টের মধ্যে থাকবে।

### Class এবং Object তৈরি করা

```dart
class Person {
  // প্রপার্টি
  String? name;
  int? age;

  // মেথড
  void displayInfo() {
    print("নাম: $name");
    print("বয়স: $age");
  }
}

void main() {
  // Person ক্লাসের একটি অবজেক্ট তৈরি করা
  Person p1 = Person();

  // প্রপার্টি অ্যাক্সেস করা
  p1.name = "Alice";
  p1.age = 25;

  // মেথড কল করা
  p1.displayInfo();
}
```

### কনস্ট্রাক্টর (Constructors)

কনস্ট্রাক্টর হলো ক্লাসের একটি বিশেষ ফাংশন যা ক্লাসের ভেরিয়েবলগুলোকে ইনিশিয়ালাইজ (initialize) করার জন্য দায়ী। এর নাম ক্লাসের নামের মতোই হয়।

```dart
class Student {
  String name;
  int id;

  // কনস্ট্রাক্টর
  Student(this.name, this.id);

  void display() {
    print("শিক্ষার্থীর নাম: $name, আইডি: $id");
  }
}

void main() {
  Student s1 = Student("Bob", 101);
  s1.display();
}
```

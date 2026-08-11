# Class in Dart

Dart is an object-oriented programming language, and everything in Dart is an object. A `class` is a blueprint for creating objects. It defines properties (variables) and methods (functions) that an object of the class will have.

### Creating a Class and Object

```dart
class Person {
  // Properties
  String? name;
  int? age;

  // Method
  void displayInfo() {
    print("Name: $name");
    print("Age: $age");
  }
}

void main() {
  // Creating an object of the Person class
  Person p1 = Person();

  // Accessing properties
  p1.name = "Alice";
  p1.age = 25;

  // Calling method
  p1.displayInfo();
}
```

### Constructors

A constructor is a special function of a class that is responsible for initializing the variables of the class. It has the same name as the class.

```dart
class Student {
  String name;
  int id;

  // Constructor
  Student(this.name, this.id);

  void display() {
    print("Student Name: $name, ID: $id");
  }
}

void main() {
  Student s1 = Student("Bob", 101);
  s1.display();
}
```

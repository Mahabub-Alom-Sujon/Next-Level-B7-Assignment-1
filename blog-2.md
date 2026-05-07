2.The Four Pillars of Object-Oriented Programming in TypeScript

Object-Oriented Programming (OOP) is built on four fundamental principles, often referred to as the "pillars" of OOP. These principles help developers create modular, maintainable, and scalable software systems. The four pillars are:

1.Encapsulation
2.Abstraction
3.Inheritance
4.Polymorphism

Let’s explore each pillar with practical TypeScript examples.

## 1. Encapsulation
### Benefits in Large Projects
- Protects internal state using `private`, `protected`, and `#private` fields.
- Prevents accidental modification from outside the class.
- Reduces cognitive load — developers only interact with a clean public API.
- Makes refactoring safer because internal changes don’t affect external code.

### 2. Abstraction
   Abstraction conceals intricate details, exposing only essential functionalities. It is realized through abstract classes or interfaces, emphasizing "what" over "how."
### Benefits in Large Projects
Creates clear, stable contracts between different parts of the system.
Enables the Dependency Inversion Principle.
Makes swapping implementations easy (e.g., different databases, payment gateways).
Improves testability through mocking.

### 3. Inheritance
   Inheritance enables a child class to acquire properties and methods from a parent class, fostering code reuse and hierarchical structures.

### Benefits in Large Projects
Eliminates code duplication for shared behavior.
Creates natural domain hierarchies.
Supports the Open/Closed Principle (open for extension, closed for modification).
Works excellently with TypeScript’s type system.

### 4. Polymorphism
   Polymorphism permits objects of varied classes to be handled via a common interface, with behavior varying by type. It includes compile-time (overloading) and runtime (overriding) forms.
### Benefits in Large Projects

Removes lengthy switch statements and type checks.
Makes code extensible — adding new types doesn’t require changing existing logic.
Enables writing generic, reusable services.

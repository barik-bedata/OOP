# Pillar 3: Inheritance

## What is Inheritance?
Inheritance is a mechanism that allows a new class (Derived Class or Child Class) to inherit the properties and methods of an existing class (Base Class or Parent Class). It represents an "IS-A" relationship.

In C#, inheritance is implemented using the `:` symbol.

## Why is it useful?
- **Code Reusability**: You don't have to write the same code again. You can reuse fields and methods of the existing class.
- **Method Overriding**: It is required to achieve runtime polymorphism (which allows a child class to provide a specific implementation of a method that is already provided by its parent class).
- **Logical Structure**: It helps in logically grouping classes together into a hierarchy.

## Example
Check the `InheritanceExample.cs` file for a practical example where `Dog` and `Cat` classes inherit common behaviors from an `Animal` base class.

---

## FAQ

**Q: Does C# support multiple inheritance?**
A: C# does **not** support multiple inheritance with classes (a class cannot have more than one base class). However, a class can implement multiple interfaces, which is a way to achieve multiple inheritance of behavior.

**Q: What is the `base` keyword used for in C#?**
A: The `base` keyword is used to access members of the base class from within a derived class. It is commonly used to call the base class constructor or to call a base class method that has been overridden in the derived class.

**Q: What does the `sealed` keyword do?**
A: If a class is declared as `sealed`, it cannot be inherited by any other class. It prevents derivation.

**Q: Do child classes inherit private members of the parent class?**
A: No, private members are not inherited. However, if the base class provides public or protected properties/methods to access them, the derived class can use those. Protected members are specifically designed to be accessible within the class and any classes derived from it.

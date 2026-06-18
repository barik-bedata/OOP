# Pillar 4: Polymorphism

## What is Polymorphism?
Polymorphism means "many forms" in Greek. In OOP, it allows objects of different classes to be treated as objects of a common base class. More importantly, it allows methods to do different things based on the object it is acting upon, even if they share the same name.

There are two main types of polymorphism in C#:

1. **Compile-time Polymorphism (Static Binding / Early Binding)**: 
   - Achieved through **Method Overloading** or **Operator Overloading**.
   - Multiple methods can have the same name but different parameters (type, number, or order).

2. **Run-time Polymorphism (Dynamic Binding / Late Binding)**:
   - Achieved through **Method Overriding**.
   - A derived class provides a specific implementation of a method that is already defined in its base class using `virtual` and `override` keywords.

## Why is it useful?
- **Flexibility**: You can write code that works on the superclass, and it will automatically work with any subclass.
- **Simplicity**: Code becomes easier to read and maintain. You don't need to remember many different method names for the same action (e.g., `AddInts()`, `AddDoubles()`, you just use `Add()`).
- **Extensibility**: It's easy to add new classes that follow the same interface or inherit the same base class without breaking existing code.

## Example
Check the `PolymorphismExample.cs` file for examples demonstrating both compile-time (method overloading) and run-time (method overriding) polymorphism.

---

## FAQ

**Q: What is Method Overloading?**
A: It is when two or more methods in the same class have the exact same name but different parameters (number of parameters, type of parameters, or both). The return type does NOT determine an overload.

**Q: What is Method Overriding?**
A: It is when a derived class provides a new, specific implementation for a method that is defined in the base class. The method signature must be identical. The base method must be marked as `virtual` or `abstract`, and the derived method must use the `override` keyword.

**Q: Can we override a non-virtual method?**
A: No, in C#, methods are non-virtual by default. You cannot override them unless they are explicitly marked with the `virtual` or `abstract` modifier.

**Q: What is the `new` keyword used for in method hiding?**
A: If a method in a derived class has the same name as a method in the base class, but the base method isn't `virtual`, you can use the `new` keyword in the derived class to explicitly "hide" the base class method. This is different from overriding.

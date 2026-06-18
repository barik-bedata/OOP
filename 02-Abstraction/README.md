# Pillar 2: Abstraction

## What is Abstraction?
Abstraction is the process of hiding the complex implementation details and showing only the essential features of an object. It allows you to focus on *what* the object does instead of *how* it does it. 

In C#, abstraction is achieved using:
1. **Abstract Classes**: Classes that cannot be instantiated and usually contain abstract methods (methods without a body) that must be implemented by derived classes.
2. **Interfaces**: Completely abstract types that only contain declarations of methods, properties, events, or indexers. Any class that implements the interface must provide the implementation for all its members.

## Why is it useful?
- **Reduces Complexity**: By hiding internal details, it makes the code easier to understand and use.
- **Code Reusability**: You can define a template (interface or abstract class) and reuse it across multiple classes.
- **Maintainability**: Changes in the underlying implementation do not affect the code that uses the abstraction.

## Example
Check the `AbstractionExample.cs` file for a practical example where we use an abstract `Shape` class to define the concept of a shape, while the specific calculations are hidden in the concrete classes like `Circle` and `Rectangle`.

---

## FAQ

**Q: Can we create an object of an abstract class?**
A: No, an abstract class cannot be instantiated directly using the `new` keyword. You must inherit from it and create an object of the derived class.

**Q: What is the difference between an Interface and an Abstract Class in C#?**
A: 
- A class can inherit from multiple interfaces, but only one abstract class.
- Abstract classes can have implementation (non-abstract methods) and fields, whereas interfaces (prior to C# 8.0) could only have method signatures.
- Abstract classes are used when classes share a common core behavior, while interfaces are used to guarantee a specific behavior across unrelated classes.

**Q: Can an abstract method have a body?**
A: No, abstract methods do not have a body. They only have a signature. The derived class MUST provide the implementation by overriding the method.

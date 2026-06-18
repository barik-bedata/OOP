# Pillar 1: Encapsulation

## What is Encapsulation?
Encapsulation is the mechanism of hiding the internal state (data) of an object and requiring all interaction to be performed through an object's methods. It is like a protective shield that prevents the data from being accessed by the code outside this shield.

In C#, we achieve encapsulation using:
1. **Access Modifiers**: Like `private`, `public`, `protected`, etc.
2. **Properties**: Using `get` and `set` accessors to control how variables are read or modified.

## Why is it useful?
- **Data Hiding**: The user has no idea about the inner implementation of the class. It will not be visible to the user that how the class is storing values in the variables.
- **Increased Security**: You can make the variables read-only or write-only.
- **Flexibility**: The code of the encapsulated class can be changed independently without affecting other classes.

## Example
Check the `EncapsulationExample.cs` file for a practical example of a Bank Account, where the balance cannot be modified directly from outside the class.

---

## FAQ

**Q: What is the difference between Abstraction and Encapsulation?**
A: Encapsulation is about **hiding the internal state and implementation details** (data hiding), whereas Abstraction is about **hiding complex implementation details and showing only the necessary features** to the outside world. Encapsulation helps to achieve abstraction.

**Q: Can we achieve 100% encapsulation in C#?**
A: Yes, by making all data members (fields) private and providing public methods or properties to access them.

**Q: What are properties in C#?**
A: Properties are special methods called accessors (`get` and `set`). They allow us to use variables as if they were public fields, while still keeping them encapsulated and executing logic when they are read or written.

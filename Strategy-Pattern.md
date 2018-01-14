# Strategy Pattern

### Design Principle

> Identify the aspects of your application that vary and separate them from what stays the same.

Move the code that will be changed often out and encapsulate it so it will not affect the rest of the code

> Program to an interface, not an implementation.

Program to super type, abstract class or interface.

**Program to an implementation**

```java
Duck d = new Duck();
d.makeSound();
```

**Program to an interface**

```java
Animal a = new Duck();
a.makeSound();

a = new Dog();
a.makeSound();
```
# Understanding Abstract Base Classes (ABC) and Protocols in Python

Python, a versatile programming language, offers different mechanisms to define interfaces and enforce contracts between objects. Two of the most prevalent are Abstract Base Classes (ABCs) and Protocols. This article explores these concepts, their differences, and their use cases.

## Abstract Base Classes (ABCs)

ABCs in Python are used to create a blueprint or template for a class, enforcing a specific interface. They define a set of abstract methods that any subclass must implement, ensuring a common set of behaviors across multiple classes.

### Key Points about ABCs:

- **Definition**: An ABC is a class that cannot be instantiated on its own and requires its abstract methods to be overridden in subclasses.
- **Usage**: They are ideal for defining a strict interface for a set of related classes.
- **Implementation**: ABCs are implemented using the `abc` module in Python, which provides utilities like `ABCMeta`, `abstractmethod`, and `ABC`.

#### Example of an ABC:

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass

    @abstractmethod
    def perimeter(self):
        pass
```

In this example, `Shape` is an ABC with two abstract methods: `area()` and `perimeter()`. Any subclass of `Shape` [must implement these methods](https://codingshortcuts.com/abc-vs-protocol-python/).

## Protocols

Protocols, introduced in [PEP-544](https://www.python.org/dev/peps/pep-0544/), offer a lightweight and flexible way to define interfaces in Python, aligning with structural subtyping (or "duck typing"). They specify methods and attributes that a class must implement to be considered compatible with the protocol.

### Key Points about Protocols:

- **Definition**: A protocol is a set of methods and/or attributes that a class should implement.
- **Usage**: Useful in dynamic programming and duck typing, focusing on an object's capabilities rather than its inheritance hierarchy.
- **Implementation**: Defined using the `typing` module in Python.

#### Example of a Protocol:

```python
from typing import Protocol

class Animal(Protocol):
    def walk(self) -> None:
        ...

    def speak(self) -> None:
        ...

class Dog:
    def walk(self) -> None:
        print("This is a dog walking")

    def speak(self) -> None:
        print("Woof!")

def make_animal_speak(animal: Animal) -> None:
    animal.speak()

>>> dog = Dog()
>>> make_animal_speak(dog)
'Woof!'
```

Here, `Animal` is a protocol, and `Dog` is a class implementing the `Animal` protocol without explicitly inheriting from it. The `make_animal_speak()` function accepts an `Animal` object as an argument, and the `Dog` object is compatible with the `Animal` protocol, [so it can be passed to the function.](https://jellis18.github.io/post/2022-01-11-abc-vs-protocol/)

## ABC vs Protocol: Understanding the Differences

While both ABCs and Protocols are used for defining interfaces, they have distinct characteristics and applications:

- **Formality**: ABCs require a more formal and strict interface definition, while Protocols allow a more informal approach.
- **Inheritance vs. Structural Subtyping**: ABCs work with inheritance, ensuring that subclasses implement the defined abstract methods. Protocols, on the other hand, focus on structural subtyping, where compatibility is based on the implementation of specific methods or attributes.
- **Flexibility**: Protocols are more flexible and suitable for dynamic programming environments where the type of an object is less rigid.

## Conclusion

In Python development, the choice between ABCs and Protocols depends on the application's requirements and the level of interface definition needed. ABCs offer a more traditional, inheritance-based approach with strict enforcement of interfaces, while Protocols provide a flexible, dynamic way to ensure objects meet certain criteria based on their capabilities.

For more in-depth information on these topics, you can refer to the [Python documentation on ABCs](https://docs.python.org/3/library/abc.html) and [PEP 544 on Protocols](https://www.python.org/dev/peps/pep-0544/).


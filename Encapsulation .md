# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

## 🧠 ALGORITHM

1. **Define the Class**:
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.

2. **Initialize Variables**:
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.

3. **Print Values**:
   - Display the private variables from within the class to demonstrate access.

4. **Instantiate the Object**:
   - Create an object of the `Rectangle` class to trigger the constructor.

---

## 💻 Program
````
class Rectangle:
    def __init__(self, length=10, breadth=5):
        self.__length = length
        self.__breadth = breadth

    def display_dimensions(self):
        print(f"Length: {self.__length}")
        print(f"Breadth: {self.__breadth}")


# Instantiate the Rectangle object
rect = Rectangle()
rect.display_dimensions()
````
## Output
```
Length: 10
Breadth: 5
```
## Result
Thus, encapsulation in Python was successfully implemented by defining the Rectangle class with private member variables __length and __breadth, initializing them using the __init__() constructor, and accessing and displaying their values from within the class.

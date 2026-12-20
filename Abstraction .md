# 🐍 Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

---

## 🧠 ALGORITHM

1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.

2. **Create Abstract Class `Shape`**:
   - Define an abstract method `calculate_area()` with `@abstractmethod`.

3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.

4. **Create Subclass `Circle`**:
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.

5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

---

## 💻 Program
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b58d5fd8-3004-4f04-ba68-a6d449a948ba" />

## Output
<img width="432" height="282" alt="image" src="https://github.com/user-attachments/assets/5cf94087-771d-4236-a98f-2c7012ac27f6" />

## Result
Thus, the abstract class Shape with the abstract method calculate_area() was successfully created and implemented in the Rectangle and Circle subclasses to compute their respective areas.

# # 🐍 Python OOP: Polymorphism with Classes

## 🎯 AIM

To create two specific classes — `Beans` and `Mango`. Then, create a **generic function** that can accept any object and determine its **type** (Fruit or Vegetable) and **color**, using polymorphism.

---

## 🧠 ALGORITHM

1. **Create Class `Beans`**:
   - Define `type()` method that prints `"Vegetable"`.
   - Define `color()` method that prints `"Green"`.

2. **Create Class `Mango`**:
   - Define `type()` method that prints `"Fruit"`.
   - Define `color()` method that prints `"Yellow"`.

3. **Define Generic Function `func(obj)`**:
   - Call `obj.type()` and `obj.color()` — this works with both `Beans` and `Mango` objects, showcasing **polymorphism**.

4. **Create Objects**:
   - Instantiate `Beans` and `Mango`.
   - Pass them to `func()` and execute the program.

---

## 💻 Program
<img width="501" height="727" alt="image" src="https://github.com/user-attachments/assets/9a369432-2895-405d-82b2-efb05e57bfaf" />
<img width="581" height="400" alt="image" src="https://github.com/user-attachments/assets/b49bc60e-a506-4e23-8da8-e8dd3ebf6af7" />

## Output
<img width="625" height="387" alt="image" src="https://github.com/user-attachments/assets/9b779070-c9a2-4dcb-bc49-9007499254e5" />

## Result
Thus, the Python program demonstrating polymorphism with classes was successfully implemented using the Beans and Mango classes along with the generic func(obj) function to call their type() and color() methods.

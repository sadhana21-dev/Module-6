# 🐍 Python OOP: Operator Overloading (Less Than `<`)

## 🎯 AIM

To write a Python program that demonstrates **operator overloading** by overloading the **less than (`<`)** operator using a custom class.

---

## 🧠 ALGORITHM

1. **Create Class `A`**:
   - Define the `__init__()` method to initialize the object with a value `a`.

2. **Overload the `<` Operator**:
   - Define the `__lt__()` method with logic:
     - If `self.a < o.a`, return `"ob1 is less than ob2"`
     - Else, return `"ob2 is less than ob1"`

3. **Create Objects**:
   - Instantiate two objects `ob1` and `ob2` with values.

4. **Use `<` Operator**:
   - Use `print(ob1 < ob2)` to trigger the overloaded behavior.

---

## 💻 Program
<img width="680" height="696" alt="image" src="https://github.com/user-attachments/assets/e7e67a01-4b98-4ac8-b3d0-581accf0234d" />

## Output
<img width="402" height="295" alt="image" src="https://github.com/user-attachments/assets/043a535d-cbad-4ad8-880c-63f907f08b89" />

## Result
Thus, the Python program demonstrating operator overloading was successfully implemented by overloading the less than (<) operator using the __lt__() method in class A, allowing two custom objects ob1 and ob2 to be compared directly.

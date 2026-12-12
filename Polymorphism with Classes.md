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
<img width="508" height="721" alt="Screenshot 2026-12-12 235459" src="https://github.com/user-attachments/assets/afaf4f2f-9484-44af-9b7b-c1771717928f" />

## Output
<img width="302" height="220" alt="Screenshot 2026-12-12 235505" src="https://github.com/user-attachments/assets/7f7552dd-9ac7-4388-9d06-c1b35e9fa27b" />

## Result
Thus, the Python program creating the Beans and Mango classes and using a generic function func(obj) to determine their type and color through polymorphism has been written, executed successfully, and the output was verified.

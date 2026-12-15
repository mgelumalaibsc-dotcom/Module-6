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
~~~
# Class Beans
class Beans:
    def type(self):
        print("Vegetable")

    def color(self):
        print("Green")

# Class Mango
class Mango:
    def type(self):
        print("Fruit")

    def color(self):
        print("Yellow")

# Generic Function
def func(obj):
    obj.type()
    obj.color()

# Main Program
obj1 = Beans()
obj2 = Mango()

func(obj1)
func(obj2)
~~~
## Output
<img width="340" height="322" alt="image" src="https://github.com/user-attachments/assets/5e91010b-2c1d-4b58-abc1-5e1fa969728c" />

## Result
Thus, the Python program demonstrating polymorphism using the Beans and Mango classes with a generic function was successfully implemented.

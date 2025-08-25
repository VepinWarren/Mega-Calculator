# 🧮 Python Calculator
This is a simple command-line calculator built in Python.
It supports basic arithmetic operations as well as advanced functions like square, square root, cube, and cube root.

# 📂 Features
1. ➕ Addition

2. ➖ Subtraction

3. ✖️ Multiplication

4. ➗ Division

5. 🔲 Square

6. √ Square Root

7. 🔳 Cube

8. ∛ Cube Root

9. ❌ Exit

# 📜 Code
```python
import math

def add(num1,num2):
    return num1 + num2
def sub(num1,num2):
    return num1 - num2 
def mul(num1,num2):
    return num1 * num2
def div(num1,num2):
    return num1 / num2 
def sq(num):
    return num*num
def sqrt(num):
    return math.sqrt(num)
def cb(num):
    return num*num*num
def cbrt(num):
    return math.cbrt(num)
while True:
    print("")
    print("----- Calculator-----")
    print("")
    print("1. addition")
    print("2. subtraction")
    print("3. multiplication")
    print("4. division")
    print("5. square")
    print("6. square root")
    print("7. cube")
    print("8. cube root")
    print("9. exit")
    print("")
    try:
        op = int(input("Enter Choice (1-9): "))
        print("")
    except ValueError:
        print("Invalid Choice.")
        quit()
    if op == 1:
        try:
            num1 = float(input("Enter The First Number: "))
            print("")
            num2 = float(input("Enter The Second Number: "))
        except ValueError:
            print("Invalid Input.")
            quit()
        print("")
        result = add(num1,num2)
        print(f"Result: {result}")
    elif op == 2:
        try:
            num1 = float(input("Enter The First Number: "))
            print("")
            num2 = float(input("Enter The Second Number: "))
        except ValueError:
            print("Invalid Input.")
            quit()
        print("")
        result = sub(num1,num2)
        print(f"Result: {result}")
    elif op == 3:
        try:
            num1 = float(input("Enter The First Number: "))
            print("")
            num2 = float(input("Enter The Second Number: "))
        except ValueError:
            print("Invalid Input.")
            quit()
        print("")
        result = mul(num1,num2)
        print(f"Result: {result}")
    elif op == 4:
        try:
            num1 = float(input("Enter The First Number: "))
            print("")
            num2 = float(input("Enter The Second Number: "))
        except ValueError:
            print("Invalid Input.")
            quit()
        print("")
        result = div(num1,num2)
        print(F"Result: {result}")
    elif op == 5:
        try:
            num = float(input("Enter The Number: "))
            print("")
        except ValueError:
            print("Invalid Input.")
            quit()
        result = sq(num)
        print(f"Result: {result}")
    elif op == 6:
        try:
            num = float(input("Enter The Number: "))
            print("")
        except ValueError:
            print("Invalid Input.")
            quit()
        result = sqrt(num)
        print(f"Result: {result}")
    elif op == 7:
        try:
            num = float(input("Enter The Number: "))
            print("")
        except ValueError:
            print("Invalid Input.")
            quit()
        result = cb(num)
        print(f"Result: {result}")
    elif op == 8:
        try:
            num = float(input("Enter The Number: "))
            print("")
        except ValueError:
            print("Invalid Input.")
            quit()
        result = cbrt(num)
        print(f"Result: {result}")
    elif op == 9:
        break
    else:
        print("Invalid Choice.")
```

# 🚀 How to Run
1. Save the file as "calculator.py"

2. Open a terminal and run:

```bash
python calculator.py
```

# ✅ Example
```text
----- Calculator -----

1. Addition  
2. Subtraction  
3. Multiplication  
4. Division  
5. Square  
6. Square Root  
7. Cube  
8. Cube Root  
9. Exit  

Enter Choice (1-9): 1  

Enter The First Number: 10  
Enter The Second Number: 20  

Result: 30.0
```
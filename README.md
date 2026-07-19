# C-Array-Continue-Break
# 🚀 Array Continue & Break Demo in C

## 📖 Overview

This project demonstrates how to use the **`continue`** and **`break`** statements while traversing an integer array in the **C programming language**.

The program stores positive, negative, and zero values inside an array. It then iterates through each element using a `for` loop, skips negative numbers using the `continue` statement, and immediately stops the loop when it encounters `0` using the `break` statement.

This project is perfect for beginners who are learning how loop control statements work together with arrays in C.

---

# ✨ Features

✅ Stores multiple integer values in an array
✅ Calculates the array size automatically using `sizeof()`
✅ Traverses the array using a `for` loop
✅ Skips negative numbers using `continue`
✅ Stops the loop when `0` is encountered using `break`
✅ Prints only positive numbers before the first zero

---

# 🛠 Technologies Used

* 💻 **Programming Language:** C
* ⚙️ **Compiler:** GCC
* 📝 **IDE/Editor:** Visual Studio Code (or any C-compatible IDE)

---

# 🧠 Program Workflow

### 📌 Step 1: Create an Integer Array

The program begins by storing positive, negative, and zero values inside an integer array.

```c
int myNumbers[] = {2, -8, 0, 7, -9};
```

---

### 📌 Step 2: Calculate the Array Length

The total number of elements is calculated automatically using the `sizeof()` operator.

```c
int length = sizeof(myNumbers) / sizeof(myNumbers[0]);
```

This method works even if you add or remove elements from the array.

---

### 📌 Step 3: Traverse the Array

A `for` loop is used to visit each element one by one.

```c
for (i = 0; i < length; i++)
```

---

### 📌 Step 4: Skip Negative Numbers

If the current element is less than zero, the `continue` statement skips the remaining part of the current iteration and moves to the next element.

```c
if (myNumbers[i] < 0) {
    continue;
}
```

---

### 📌 Step 5: Stop at Zero

If the current element is `0`, the `break` statement immediately terminates the loop.

```c
if (myNumbers[i] == 0) {
    break;
}
```

---

### 📌 Step 6: Print Positive Numbers

If the current element is positive, it is printed to the console.

```c
printf("%d\n", myNumbers[i]);
```

---

# 📤 Expected Output

```text
2
```

---

# 🔍 Output Explanation

Array Elements:

```text
{2, -8, 0, 7, -9}
```

| Value | Action                        |
| ----: | ----------------------------- |
|   ✅ 2 | Printed                       |
| ⏭️ -8 | Skipped using `continue`      |
|  🛑 0 | Loop terminated using `break` |
|   ❌ 7 | Not executed                  |
|  ❌ -9 | Not executed                  |

📌 **Final Output**

```text
2
```

---

# 📚 Concepts Covered

* 📦 Arrays in C
* 🔁 `for` Loop
* 🔍 `if` Statement
* ⏭️ `continue` Statement
* 🛑 `break` Statement
* 📏 `sizeof()` Operator
* 🔄 Array Traversal
* 🎯 Loop Control Statements

---

# 🎓 Learning Outcomes

After completing this project, you will be able to:

* ✅ Store multiple values in an array.
* ✅ Calculate an array's length dynamically.
* ✅ Traverse an array using a loop.
* ✅ Understand the purpose of the `continue` statement.
* ✅ Understand the purpose of the `break` statement.
* ✅ Differentiate between `continue` and `break`.
* ✅ Write cleaner and more efficient loop logic in C.

---

# 📂 Repository Structure

```text
📦 Array-Continue-Break-Demo
 ┣ 📜 main.c
 ┗ 📄 README.md
```

---

# 👨‍💻 Author

**Khari**

🌱 Learning C Programming one project at a time.
⭐ If you found this project helpful, consider giving it a star!

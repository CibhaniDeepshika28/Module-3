# Module-3
# 🧹 Strings-Remove Nth Index Character from a String

## 🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

## 🧠 Algorithm
1. Define a function named `remove` that takes the input string as an argument.
2. Read the index `n` from the user input.
3. Initialize an empty string `a` to store the new string.
4. Iterate over each index of the string using a `for` loop.
5. Check if the current index `i` is not equal to `n`.
6. If `i != n`, append the character at index `i` to string `a`.
7. After the loop, return the modified string `a`.
8. Print the final result.

## 💻 Program
```
def remove(s):
    n = int(input("Enter the index to remove: "))
    a = ""
    
    for i in range(len(s)):
        if i != n:
            a += s[i]
            
    return a

text = input("Enter a string: ")
result = remove(text)
print("Modified string:", result)
```

## Output
<img width="305" height="90" alt="Screenshot 2026-12-10 121720" src="https://github.com/user-attachments/assets/f2aee3c7-d8a9-4b18-8384-4143e0af4f7b" />

## Result
program has been executed successfully

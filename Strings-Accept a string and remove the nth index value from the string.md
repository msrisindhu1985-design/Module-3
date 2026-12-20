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
def remove(s):
    # Read the index to remove from the user
    n = int(input("Enter the index to remove: "))
    a = ""

    # Rebuild the string excluding the character at index n
    for i in range(len(s)):
        if i != n:
            a += s[i]

    return a

# Accept string input from the user
text = input("Enter a string: ")
result = remove(text)
print("Updated string:", result)


## Output
Enter a string: python
Enter the index to remove: 2
Updated string: pyhon


## Result
Thus, the Python program to remove the character at a specified index from a string using a remove() function and loop has been executed successfully, and the output was verified.

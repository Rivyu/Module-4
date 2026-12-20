# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
```
dict1 = {'b': 'banana', 'a': 'apple', 'd': 'grapes', 'c': 'cherry'}

# Sort dictionary by keys
sorted_keys = dict(sorted(dict1.items()))

# Sort dictionary by values
sorted_values = dict(sorted(dict1.items(), key=lambda x: x[1]))

print("Original Dictionary:", dict1)
print("Dictionary sorted by keys:", sorted_keys)
print("Dictionary sorted by values:", sorted_values)
```
## Sample Output
```
Original Dictionary: {'b': 'banana', 'a': 'apple', 'd': 'grapes', 'c': 'cherry'}

Dictionary sorted by keys: {'a': 'apple', 'b': 'banana', 'c': 'cherry', 'd': 'grapes'}

Dictionary sorted by values: {'a': 'apple', 'b': 'banana', 'c': 'cherry', 'd': 'grapes'}
```
## Result
The Python program to sort a dictionary's keys and values in alphabetical order was executed successfully.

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

## 🧪 Program

```python
data = {'banana': 3, 'apple': 5, 'cherry': 1, 'date': 4}

print("Original dictionary:", data)

sorted_by_keys = dict(sorted(data.items()))
print("Sorted by keys:", sorted_by_keys)

sorted_by_values = dict(sorted(data.items(), key=lambda item: item[1]))
print("Sorted by values:", sorted_by_values)
```

## Sample Output

```
Original dictionary: {'banana': 3, 'apple': 5, 'cherry': 1, 'date': 4}
Sorted by keys: {'apple': 5, 'banana': 3, 'cherry': 1, 'date': 4}
Sorted by values: {'cherry': 1, 'banana': 3, 'date': 4, 'apple': 5}
```

## Result

The program sorted the dictionary alphabetically by its keys and by its values. Sorting by keys gave `{'apple': 5, 'banana': 3, 'cherry': 1, 'date': 4}`, and sorting by values in ascending order gave `{'cherry': 1, 'banana': 3, 'date': 4, 'apple': 5}`. The values here are numbers, so the value sort is numerical rather than alphabetical; this is the order the `sorted()` call with `key=lambda item: item[1]` produces.

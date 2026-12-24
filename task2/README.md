# # Task 2: Data types and type conversion

Notebook: [task2.ipynb](task2.ipynb)

1. **Data types:** created variables of type int, float, bool, str, complex and None, and checked their types with `type()`.
2. **Type conversion:** `int()` cuts off the decimal part (`7.9` becomes `7`, `-7.9` becomes `-7`). `float()` turns whole numbers and text into decimal numbers, and `str(100) + "1"` gives `"1001"` because `+` joins strings.
3. **Complex numbers:** `3 + 4j` has a real part and an imaginary part. `int()` cannot convert it, because an integer holds only one whole number, so Python raises a `TypeError`.
4. **`ord()` and `chr()`:** `ord()` gives the number code of a character and `chr()` does the reverse. `"A"` is 65 and `"a"` is 97.
5. **Truthiness:** `bool()` gives `False` for zero, an empty string and `None`, and `True` for non-zero numbers and non-empty strings.

# Task 5: Comparison, logical, bitwise, identity and membership operators

Notebook: [task5.ipynb](task5.ipynb)

## 1. Comparisons

Every comparison answers with `True` or `False`. Here they give True, False, True and True. `==` asks "are they equal?" and `!=` asks "are they different?". The chained `18 <= age <= 60` checks both limits at once.

## 2. String comparison

Python compares strings letter by letter using their number codes. `"a"` is 97 and `"b"` is 98, so `"apple" < "banana"` is True. `"Z"` is 90, which is smaller than 97, so `"Zebra" < "apple"` is also True. All capital letters come before small letters.

## 3. Logical operators and short-circuit

`and` needs both sides to be true, `or` needs at least one, and `not` flips the value.

**Short-circuit** means Python stops as soon as it knows the answer, and returns the value it stopped at. In `"" or "guest"` the empty string is false, so Python moves on and returns `guest`. In `0 and 5` the 0 is already false, so it returns `0` without looking at 5.

## 4. Bitwise operators

`a = 12` is `1100` and `b = 10` is `1010`. Bitwise operators work on one bit at a time.

| Operation | Rule | Binary | Result |
|---|---|---|---|
| `a & b` | 1 only if both bits are 1 | `1000` | 8 |
| `a \| b` | 1 if either bit is 1 | `1110` | 14 |
| `a ^ b` | 1 if the bits are different | `0110` | 6 |
| `~a` | flips every bit | | -13 |
| `a << 2` | shift left by 2, adding zeros | `110000` | 48 |
| `a >> 2` | shift right by 2, dropping bits | `11` | 3 |

`~a` is negative because Python treats flipped bits as a signed number: `~a` is always `-a - 1`. Shifting left by 2 multiplies by 4, and shifting right by 2 divides by 4.

## 5. Identity: `is` and `==`

`==` checks whether two **values** are equal. `is` checks whether two names point to the **same object** in memory. Here `y = x` makes both names point to one object, so `x is y` is True. Two objects can be equal without being the same one, for example two separate lists with the same items, so use `==` to compare values.

## 6. Membership

`in` checks whether something is found inside a string, and `not in` checks that it is missing. `py` is inside `python` (True), `java` is not (False), and there is no `a` in `sky` (True).

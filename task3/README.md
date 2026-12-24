# Task 3: Number systems

Notebook: [task3.ipynb](task3.ipynb)

In this task I looked at how the same number can be written in different ways: decimal, binary, octal and hexadecimal.

## Digit range of each system

Each system only uses a fixed set of digits:

| System | Base | Digits used | Prefix in Python |
|---|---|---|---|
| Binary | 2 | 0 to 1 | `0b` |
| Octal | 8 | 0 to 7 | `0o` |
| Decimal | 10 | 0 to 9 | none |
| Hexadecimal | 16 | 0 to 9, then A to F (10 to 15) | `0x` |

## 1. Turning decimal into binary by hand

Instead of using `bin()`, I did it step by step. I kept dividing the number by 2 and noted the remainder each time:

- `n % 2` gives the remainder (a 0 or a 1)
- `n // 2` halves the number for the next step

The trick is to read the remainders **from the last one to the first**.

- **45** took six steps and became `101101`
- **156** took eight steps and became `10011100`

## 2. Checking my answers

I ran `bin(45)` and `bin(156)`, and both matched what I got by hand. The `0b` at the start just tells us the number is in binary.

## 3. Going back from binary to decimal

Every position in a binary number is worth a power of 2. So for `101101` I added up only the places that have a 1:

`32 + 8 + 4 + 1 = 45`

## 4. Octal and hexadecimal

| Number | Binary | Octal | Hexadecimal |
|---|---|---|---|
| 45 | `0b101101` | `0o55` | `0x2d` |
| 156 | `0b10011100` | `0o234` | `0x9c` |

`0b101101`, `0o55` and `0x2D` all print as **45**. They are not different numbers, just different ways of writing the same one. The prefix tells Python which system to read it in.

In hexadecimal we run out of digits after 9, so letters take over: `A` is 10 and so on up to `F`, which is 15. That makes `0x2D` equal to 2 × 16 + 13 = 45.

# Task 4: Arithmetic operators

Notebook: [task4.ipynb](task4.ipynb)

## 1. Item totals

I saved each price and quantity in its own variable. Multiplying them gives the line total (200, 100 and 800), and adding the three gives a grand total of **1100**.

## 2. Discount

10 percent means 10 out of every 100, so I multiplied by 10 and divided by 100. The discount is **110.0** and the amount to pay is **990.0**. They show `.0` because `/` always gives a float.

## 3. Packing with `//` and `%`

`//` tells me how many times 12 fits into 50 completely (**4 boxes**). `%` gives what remains (**2 pens**). Check: 4 x 12 + 2 = 50.

## 4. Savings growth with `**`

`**` means "to the power of". Growing 10 percent a year means multiplying by 1.10 each year, three times. The answer is **1331** rupees. The first line shows a tiny extra decimal because computers cannot store 0.10 exactly, so I also rounded it to 2 places.

## 5. Precedence (BODMAS)

Python follows BODMAS. In `10 + 5 * 2` the multiplication happens first, so it is 10 + 10 = **20**. In `(10 + 5) * 2` the brackets happen first, so it is 15 x 2 = **30**. Same numbers, different order, different answer.

## 6. Running total with `+=` and `*=`

`total += x` is a short way of writing `total = total + x`, so the total grows step by step: 200, 300, 1100. `*=` works the same way for multiplication, so the notebook quantity goes from 4 to **8**.

## 7. Edge case: `-7 // 2` and `-7 % 2`

- `-7 // 2` gives **-4**. Normal division gives -3.5, and `//` always rounds **down** (towards the smaller number), so it goes to -4, not -3.
- `-7 % 2` gives **1**. Python keeps this rule true: `(-7 // 2) * 2 + (-7 % 2) = -7`, which is `-4 * 2 + 1 = -7`. So the remainder has the same sign as the number we divide by, here 2.

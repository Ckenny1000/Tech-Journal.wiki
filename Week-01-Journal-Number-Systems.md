(Number Systems — Decimal, Binary, Octal and Hexadecimal)

Number Systems and How They Work:

In number systems zero is special as it's a place holder value.
there are four common types of number systems Decimal, binary, octal, hexadecimal
base indicates the difference in amount of numbers used i.e. binary is base 2 and only use 0,1 while 
base 10 uses [0-9]

Base 10 (Decimal) — Represent any number using 10 digits [0–9]
Base 2 (Binary) — Represent any number using 2 digits [0–1]
Base 8 (Octal) — Represent any number using 8 digits [0–7]
Base 16(Hexadecimal) — Represent any number using 10 digits and 6 characters [0–9, A, B, C, D, E, F] 
 
In base 10 value is increased by 10x when moved over to the left ex: 10,100,1000
In base 2 or binary each position left increases by 2x

The 3 Universal Rules for Building ANY Number System:

Start with your available symbols (0-9 for decimal, 0-1 for binary, etc.)
When you run out of symbols, add a new digit to the left and reset the right digit to 0
Keep repeating this pattern - when all positions are at their max symbol, reset them to 0 and add 1 to the left

All number systems follow the same pattern of counting by moving the number over to the left to increase they just have a different amount of symbols available so by learning how one works you can apply it to the others.


Binary Numbers and Base Systems as Fast as Possible:

[0-9] is all the symbols used in base ten in order to keep counting simple 
Positional notation as each digit to the left of the previous needs to have a value 10X of the previous

In the case of binary each new digit is 2x of digit to the right from x1-x128
positional notation applies to all base systems. 
base ten was adopted because most likely we have 10 fingers making it easier to count.
Use Alphanumeric characters are used to represent higher than 10 digits use letter to represent numbers allowing for quintillions of numbers


Signed and Unsigned Numbers:

A "word" for computers is a data unit with a defined bit length 32 or 64, comprised of binary digits that a CPU can process at once.

MSB (Most Significant Bit): Leftmost bit - has the most "weight"
LSB (Least Significant Bit): Rightmost bit - has the least "weight"

the start of a "word" is the most significant bit and the end is the least significant bit ex: (0000 0000 0001 1111)
computers use both negative and positive numbers and use singed bit to differentiate the two.

Unsigned Numbers:

Only represent positive numbers (including zero)
With 32 bits: can represent 0 to 4,294,967,295 (that's 2³² - 1)
Every bit pattern maps to exactly one positive number

Signed Numbers (Two's Complement):

Can represent both positive AND negative numbers
Key insight: The leftmost bit (sign bit) determines if number is positive or negative

Sign bit = 0 → positive number
Sign bit = 1 → negative number


The sign bit has "negative weight" in calculations

Example that helped me understand:
Binary 1011 in 4-bit two's complement = -8 + 2 + 1 = -5
(The first 1 is worth -8 because it's the sign bit)
Converting Between Different Bit Sizes:

Zero Extension (for unsigned): Add 0s to the left
Sign Extension (for signed): Copy the sign bit to fill the new positions



In summary, I learned how to count in binary and how computers use it. How positional notion applies to all base systems meaning you can apply to all and its how value increase as number move to the left. Signed vs unsigned numbers, and how computers store negative numbers.










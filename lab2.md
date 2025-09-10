### Python functions
```
def my_function(a: int, b: int) -> int, int:
    return a + b, b + c

foo, bar = my_function(2, 3)
```

### 1. The legs of a right triangle a and b are given.
Find its hypotenuse c and the perimeter P.

Given a triangle with sides a, b, and c. a^2 + b^2 = c^2

Python syntax for raising to a power: 
`a**2 + b**2 = c**2`

Create a function called `find_triangle_values(a: int, b: int) -> float, int`

Answer:
```
import math

def find_triangle_values(side_a: int, side_b: int) -> float, int:
    c_squared = side_a**2 + side_b**2
    side_c = sqrt(c_squared)

    perimeter = side_c + side_a + side_b
    hypotenuse = side_c
    return side_c, perimeter

hyp, perim = find_triangle_values(3, 4)
print(hyp)
print(perim)
```

### 2. Variables A, B, and C are given.
Change their values so that the content of A moves to B, B to C, and C to A. Output the new values of the variables A, B, and C. 

### 3. A two-digit number is given.
Find the sum and product of its digits.

### 4. An integer is given.
If it is positive, add 1 to it.
If it is negative, subtract 2 from it.
If it is zero, replace it with 10.
Output the resulting number.

### 5. Three numbers are given.
Find the smallest among them
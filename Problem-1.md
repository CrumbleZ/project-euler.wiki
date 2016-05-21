# Problem 1

## Problem

Find the sum of all the multiples of 3 or 5 below 1000.

## Explanations

### The easy solution

No big deal here. Iterate over values from [0, 1000[ and grab them if the remainder of their division by 3 or 5 is 0. This means it's a multiple of it. Once the list is there, simply sum their values.

### The thought-through solution

If we think the problem a bit deeper, we can generate the multiples of 3 and 5 without iterating through all the values in the interval [0, 1000[.

Every once in a while, there will be a value that is both a multiple of 3 and 5. The lowest of these existing values is called the Lowest Common Multiple (LCM).

LCM(3, 5) = 15

If we write down the multiples of 3 and 5 to twice the LCM(3, 5) we get the following :

| Multiple | 3 | 5 | 6 | 9 | 10 | 12 | 15 | 18 | 20 | 21 | 24 | 25 | 27 | 30 |
|----------|---|---|---|---|----|----|----|----|----|----|----|----|----|----|
| Add      | 3 | 2 | 1 | 3 | 1  | 2  | 3  | 3  | 2  | 1  | 3  | 1  | 2  | 3  |

Starting from 0, I listed the additions necessary to get the next multiple of 3 or 5. Up until the LCM, we can say nothing about that serie of additions, but once we get past it, we see that this serie starts repeating up until the next multiple of the LCM.

So we could use this sequence to generate our multiples without never ever needing to check if the next generated value is a multiple of 3 or 5.
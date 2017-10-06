# Problem 1 : Multiples of 3 and 5
The initial code was looking like this

`print(sum(value for value in range(1000) if value % 3 == 0 or value % 5 == 0))`

I transformed it to use `set` and union operator `|`. Thus, we avoid the comparison cost which is included within the `set` ; and we get the needed numbers without having to "build" a list, but by merging two sets, which is processed faster as a built-in component. We end up with this code

`print(sum(set(range(0, 1000, 3)) | set(range(0, 1000, 5))))`

# Problem 2 : Even Fibonacci numbers
Needing only even-valued terms in the sequence, we could write a generator that would save us a few operations.
We know for a fact that the addition of two odd or two even numbers will give an even number as a result, whereas the addition of one odd and one even number will give us an odd number as a result. As the Fibonacci sequence is an addition sequence, we can determine a pattern of odd and even numbers.

Starting with 0 (considering it even) and 1, we get the following :
```0 - 1 - 1 - 2 - 3 - 5 - 8 - 13 - 21 - 34 ...```
```EVEN - ODD - ODD - EVEN - ODD - ODD - EVEN - ODD - ODD - EVEN ...```

The repeating pattern we get here is `EVEN - ODD - ODD`. Now for our specific problem, we need to shift that a bit because the problem states we start the sequence with `1` and `2`. But whatever the starting numbers, the even-odd pattern will always consist of three elements with that `1:2` ratio.
# Problem 1 : Multiples of 3 and 5
The initial code was looking like this

`print(sum(value for value in range(1000) if value % 3 == 0 or value % 5 == 0))`

I transformed it to use `set` and union operator `|`. Thus, we avoid the comparison cost which is included within the `set` ; and we get the needed numbers without having to "build" a list, but by merging two sets, which is processed faster as a built-in component. We end up with this code

`print(sum(set(range(0, 1000, 3)) | set(range(0, 1000, 5))))`
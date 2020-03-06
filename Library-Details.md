## numbertheory:
#### primeNumbersBelowCeiling:  
This program creates a slice of all the numbers from 2 to the max prime size 'ceiling'. It uses a Euclidean sieve/Sieve of Eratosthenes to then find all the primes in the slice.

#### primeNumbersContinuously:  
This uses again an Euclidean sieve/Sieve of Eratosthenes but in parts. The program takes one small slice, the size of which is defined by the user and finds all the primes in that slice before moving on to a new slice. For each new slice it must check all the new numbers against the current prime numbers before sieving.

#### primeFactorisation:  
This program provides the prime factorisation of a number. It simply checks whether each prime number in order is a factor and if so, how many times, before moving on to the next prime.

#### lowestCommonMultiple:  
Returns the lowest common multiple of a group of numbers. lcm by raising each prime factor to the maximum number of times that prime factor appears in any of the numbers and then multiplying each of these results.

#### divisors:  
 - Function to return the number of divisors a number has using its prime factorisation.  
![Insert explanation here (You can't see the picture)](https://raw.githubusercontent.com/andrew-field/testing-go/master/images/numberOfDivisors.png)
 - Functions to get all the divisors of a number.
 - Brute force functions to get all the divisors of a number.

#### digitsOfNumber:
 - Functions to fill a channel with the digits of both normal integers and big.Ints. 
 - Functions to return a slice of all the digits of both normal integers and big.Ints.
 - Functions to return the number of digits an integer and big.Int has.

#### maximumPathSumOfPyramid:
Two functions to calculate the maximum sum of every path from top to bottom of a pyramid while
moving only to adjacent numbers on the row below.

#### nthPrimeNumber:
Returns the prime number at position n. For instance, the 7th prime number is 17.

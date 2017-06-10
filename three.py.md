# Problem 3
## Overview
Problem 3 involved finding the maximum prime factor of a given number.

This problem was not as simple as the first two problems. I initially attempted a brute force approach in which I iterated through all of the odd numbers less than half the given number, testing the iterator value for primality and whether the given number was divisible by the iterator value before updating the maximum prime factor value. Not surprisingly, this approach did not provide a fast enough execution time. 

I found a solution by realizing I just needed to factor the number and return the maximum factor. The solution thus became a divide-and-conquer algorithm that significantly reduced the execution time. This solution was implemented by using a recursive "factor" function.
## Elements
* recursive functions
* divide-and-conquer algorithm
* while loops
* basic operators
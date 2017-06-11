# Problem 4
## Overview
Problem 4 involved finding the maximum "palindrome number" (indistinguishable in reversed order) that was a multiple of two three digit numbers.

This problem was reasonably simple. To determine if the number was a palindrome, I converted the number to a string in order to make it iterable. I initially had an error in my script's boolean function to check for divisibility by a three digit number- isThreeDigitDivisible(x) because I was checking for divisibility by a three digit number (the multiplicand let's say), and I was not checking whether the multiplier (x divided by the multiplicand) was also three digits as required in the problem formulation. I solved this by the inclusion of the code segment: _len(str(int(x/i))) == 3_ where _len()_ is for length (is it three digits?), _str()_ is for string conversion to make it an iterable datatype for the _len()_ function, and _int()_ is an initial conversion necessary because division results in a floating point number and we don't want .0 appended to our number and factored into the string length.  

The execution time is a little slow (a couple seconds) but not slow enough to desire rewriting at this time. 

## Elements
* type conversion
* iterable datatypes
* basic functions
* while loops
* basic operators
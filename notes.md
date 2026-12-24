# Lab 9 notes
 
## Task 1: arrays
1. What does unset() leave behind in the keys of an indexed array? 
The unset() remove the element from the array but the index is same.

2. Why did array_filter print keys 2, 3, 4? How do I get a fresh list? 
The array_filter() function printed 2, 3, 4 because they are original keys. To print fresh list we can use array_value function.

3. What is the PHP equivalent of JavaScript's map, filter and reduce? 
In php we use array_map, array_filter and array_reduce.

4. What does usort need as its second argument, and what does <=> return? 
The usort() needs a comparison function as its second argument. <=> compares two values and returns -1, 0, or 1.

5. Why is an array of records the same shape as JSON? 
It contain multiple associative arrays. It has same structure as JSON objects inside a JSON array.






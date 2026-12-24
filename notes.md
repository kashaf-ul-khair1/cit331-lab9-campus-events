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

## Task 2: storage
1. What does LOCK_EX do and why does a web application need it?
It allow only one person to write to the file at a time. It helps protect the data.

2. What does loadEvents return when the file is damaged? Why not let the error show? 
It returns an empty array. This prevent the website from crashing because of damaged file.

3. Why is the data folder blocked with .htaccess? 
It stop visitors from opening the json file directly and protects the data.

4. What did the test page print for each row? 
Step	Result
Events before	6
Next ID	7
Saved with a temporary event	Yes
Events while the temporary one exists	7
findEvent(7) found it	Yes
Restored the original list	Yes
Events after restoring	6

5. What would happen to the data if two visitors saved at the same instant without a lock? 
One visitor changes could overwrite the other visitors changes and some data could be lost.






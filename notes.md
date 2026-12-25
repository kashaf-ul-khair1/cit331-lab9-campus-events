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

## --------------------------------------------------------------------------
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

## --------------------------------------------------------------------------
## Task 3: list
| Address | Events shown |
| category=Workshop | 2 |
| when=upcoming | 4 |
| when=past | 2 |
| q=lab | 3 |
| category=Talk&when=past | 0 |
 
1. What does `use ($category, $when, $q, $today)` do in the filter function? 
It allow the filter function to use these variables from outside the function.

2. Why is the date compared as a string ("2027-01-12" < "2027-02-01") and why does this work? 
Dates are written in yyyy-mm-dd format so PHP can compare them in correct order.

3. Why are the flash messages looked up in an array instead of printed? 
It only show safe messages and stop the harmful code from running.

4. Which array functions calculate the statistics? 
count(), array_sum() and array_unique() are array functions that calculate the statistics.

## --------------------------------------------------------------------------
## Task 4: add
1. What is Post-Redirect-Get and which problem does it solve? 
after submitting the form page redirect to another page. It stop the form from submitting again when we refresh.

2. Which function validated the seats? What does it return for "ten"? 
filter_var() function checks the seats. It returns false for "ten" because it not a number.

3. How is the date validated (two checks)? 
It checks the date format and make sure the date is valid.

4. What was the message when I changed the category value in DevTools? 
In website it showed an error because Hacking is not allowed.

5. Where should text be escaped: when it is saved or when it is printed? Why?
Text should be escaped when it is printed. It stop html and js code from running.

## --------------------------------------------------------------------------
## Task 5: delete and export
Address|	    Status   |	What the page shows
events.php|    	  200    |	Events list
delete.php|	      405    |  Method Not Allowed 
nonexistent.php|  404    |  Page not found
data/events.json| 403    |  Access forbidden
export.php|       200    |  CSV file download

 
1. Why must delete use POST? 
POST is used to delete an event safely.

2. What do the two headers in export.php do? 
They tell the browser to download the file as csv.

3. Why does delete.php use basename() before unlink()? 
It helps stop users from deleting the wrong files.

4. What does fputcsv do for a value that contains a comma? 
It put the value in quotes so comma does not break columns.

## --------------------------------------------------------------------------
## Task 6: upload
| Test | Result |
| Normal PNG | uploaded successfully |
| File over 1 MB | file size is too large |
| fake.jpg (really text) | not a real image |
| shell.png (really PHP) | not a real image |
 
1. Why is the real type checked with finfo and not with the file name or the browser's type? 
because file names can be change. finfo check what type of the file really is.

2. Why does the file get a random name? 
to avoid files having the same name and replace each other.

3. What does .htaccess in uploads protect against? 
It stop uploaded PHP files from running on server.

4. Which PHP settings limit upload size? (Search upload_max_filesize in php.ini.) 
upload_max_filesize set the maximum file size
post_max_size sets the maximum size of the whole upload.

## --------------------------------------------------------------------------
## Task 7: attack table
| # | What I did | What happened | Code that stopped it |
| 1 | Add script code in title | No alert appeared, it shown as a text  | e |
| 2 | Add script code in search.  | it show as a text | e |
| 3 | Open delete.php directly. | 405 error appear| POST |
| 4 | Change ID to abc | Event was delete because browser sent number | filter_var (testnotpass) |
| 5 | Upload  2 MB image | file size error | file size check |
| 6 | Upload a text file fake.png | image error appear | finfo |
| 7 | opened data, upload folders. | 403 forbidden | htaccess |
| 8 | sent wrong id to api | json error appear | id check |


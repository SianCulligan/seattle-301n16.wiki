RegEx:
* Extracts information from any text by searching for one or more matches of a specific search pattern.
* You can actually use this tool in (almost) all programming languages ​​(JavaScript, Java, VB, C #, C / C++, Python, Perl, Ruby, Delphi, R, Tcl, and

Uses: Regular expressions are used in search engines, search and replace dialogs of word processors and text editors, in text processing utilities such as sed and AWK and in lexical analysis. (src: https://en.wikipedia.org/wiki/Regular_expression)
* data validation
* data scraping
* data wrangling
* string parsing
* string replacement 
* syntax highlighting, file renaming, packet-sniffing 


## Cheat sheet: 
### Anchors
* **^**The        matches any string that starts with "The"
* end**$**        matches a string that ends with end
* **^**The end**$**   exact string match (starts and ends with The end)
* **roar**        matches any string that has the text roar in it

### Quantifiers — * + ? and {} - _Greedy operators_
* abc*        matches a string that has ab followed by zero or more c -> 
* abc+        matches a string that has ab followed by one or more c
* abc?        matches a string that has ab followed by zero or one c
* abc{2}      matches a string that has ab followed by 2 c
* abc{2,}     matches a string that has ab followed by 2 or more c
* abc{2,5}    matches a string that has ab followed by 2 up to 5 c
* a(bc)*      matches a string that has a followed by zero or more copies of the sequence bc
* a(bc){2,5}  matches a string that has a followed by 2 up to 5 copies of the sequence bc

### Boundaries — \b and \B
* \babc\b          performs a "whole words only" search

### OR operator — | or []
* a(b|c)     matches a string that has a followed by b or c
* a[bc]      same as previous
* Character classes — \d \w \s and .
* \d         matches a single character that is a digit 
* \w         matches a word character (alphanumeric character plus underscore) 
* \s         matches a whitespace character (includes tabs and line breaks)
* .          matches any character

Avoid the usage of `.` in favor of a more strict regex for better results.
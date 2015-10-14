#####The Modifiers class handles the role of altering the HTML string, in specific, linear methods. You can remove tabs, remove newline characters, remove space entities, get the indexes of all brackets, remove them, and more.

`delete_newlines(charlst)`: 
* Takes a list of characters(len == 1 strings) and deletes all of the \n new line characters in them.

`delete_tabs(charlst)`: 
* Takes a list of characters(len == 1 strings) and deletes all of the \t tab characters in them.

`delete_section(charlst, start, end)`:
* Deletes a slice of a character list. Equivalent to `del [a:b]`

`find_first_bracket(charlst)`:
* Returns the index bounds in a tuple of the first <> bracket that appears in the character list.

`find_all_brackets(charlst)`:
* Returns a last of tuples that, in each tuple contains the index bounds of each <> bracket in the character list.

`remove_first_bracket(charlst)`:
* Deletes the first bracket <> that appears in the character list. Removes all contents inside of the bracket as well.

`remove_all_brackets(charlst)`:
* Deletes all the <> brackets and their contents within the character list in exponential time. This method is slower, but more accurate than the split method using regular expressions.

`split_from_brackets(string)`:
* Takes a string, and splits that string by the appearance of <> brackets in the string. This method is faster than remove_all_brackets, but not as accurate since it does not scan through the entire string every time it removes a bracket.

`remove_symbols(charlst)`:
* Takes a character list, and removes all non-textually relevant symbols: `- + ( ) { } [ ] = ^`
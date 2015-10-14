#####The Filters class allows you to take a list of string fragments from an HTML doc, usually produced by modifiers.split_from_brackets, and filter out fragments you do not want, or only retrieve certain fragments you want.

`filters.contains_numbers(splitlst)`:
* Returns the strings in splitlst that contain at least one number that is at least one digit in length.

`filters.only_numbers(splitlst)`:
* Returns the strings in splitlst that are entirely composed of numbers.

`filters.no_numbers(splitlst)`:
* Returns the strings in splitlst that have absolutely no numbers in them.

`filters.contains_phrase(phrase, splitlst)`:
* Returns the strings in splitlst that contain the string phrase.

`filters.no_phrase(phrase, splitlst)`:
* Returns the strings in splitlst that do not contain the string phrase.

`filters.contains_words(words, splitlst)`:
* Returns the strings in splitlst that contain any of the strings in words.

`filters.contains_words_spaced(words, splitlst)`:
* Returns the strings in splitlst that contain any of the strings in words in a spaced pattern. Reddish will not return for red, but will return for red shoes.

`filters.contains_id(ident, splitlst)`:
* Returns the string in splitlst that contains the HTML id, ident. Will only work if tags are still present in splitlst.

`filters.contains_value(val, splitlst)`:
* Returns the string in splitlst that contains the HTML value, val. Will only work if tags are still present in splitlst.



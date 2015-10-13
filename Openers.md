#Openers

The openers class handles the task of retrieving an HTML string from a website, in part by utilizing the python requests library. It only handles HTML in an plain python string or bytestrings, it does not support Unicode strings. It can however, convert unicode strings to python strings by handling an exception.

`openers.open_site(link)`:
* opens a site from a link and returns the HTML string from the requests.text function. Will decode unicode strings to normal strings by exception.

`openers.open_bytesite(link)`:
* Opens a site from a link and returns the HTML in a byte string(UTF-8).

`openers.site_charlst(link)`:
* Opens a site from a link and returns the list of characters from the HTML string directly.
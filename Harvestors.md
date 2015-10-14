######The harvestors class abstracts HTML strings into Python data structures like lists, dictionaries, sets, and counted dictionaries. These methods can be built on top of each other to create more functionality.

`harvestors.tag_count(string)`:
* Takes an HTML text string( not a link ) and returns a dictionary that contains the HTML tags used in the page as keys and the amount of them as values. Leading and trailing tags, such as <h1> and </h1> are treated as distinct entries.

`harvestors.tag_lst(string)`:
* Takes an HTML string and returns a list of tags used in the string, within the order they appear. Repeated tags are also included.
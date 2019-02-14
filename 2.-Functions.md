# core functions
* multi-user support
* basic user profiles
* basic statistics
* activity logging
* notes
    * creating notes
    * editing notes
    * re-naming notes
    * deleting notes
    * fullscreen editing support
    * fulltext search (via datatables)
    * importing text notes (single or multiple text files)
    * exporting notes dump (tab-separated csv file)
* admin section with user-management
* live search


## About the search function
The search function is somehow the most important part of monoto - at least for me as developer and primary user of this software.

The search covers both: `note-title` and `note-content`.



### How to search
You can search for multiple strings, strings are divided by blanks/spaces.

#### Searching for multiple strings
If you enter the following in the search field

`foo bar`

monoto will find all notes which do contain `foo` and `bar` somewhere in the note title or note content

#### Searching for strings which contain spaces
If you enter the following in the search field

`"foo bar"`

monoto will find all notes which do contain `foo bar` somewhere in the note title or the note content.










 
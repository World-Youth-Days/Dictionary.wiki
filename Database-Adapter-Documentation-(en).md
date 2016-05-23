#Db_Adapter.py#
This class gets a database connection, then performs queries and table management in a local SQLite3 database file.
## Initial notes ##
By 'word' I mean word id by default.    
By 'tag' I mean tag name without # (<=> name of table in db) by default.


##Members##
**self.db**    
Instance of db connection using python `dataset` module. Path to db file should be passed
in constructor (some default one is defined).    
**self.words**    
Gives reference to db table containing all word in the dictionary.    
**self.tags**    
Gives reference to table containing all tags names.    
**self.new_word**    
Python `dict` containing all necessary column names for a word record.    



##Methods##


###Manage database, get reference###

**def \_\_init\_\_(self, path_file):**    
	Opens database connection,
	creates schema for word record under `self.new_word`,
	grabs `'words'` and `'tags'` tables from db.    
	Path to db file must be formated like:    
	*  (Linux)    
		`sqlite:////home/hubert/Documents/db/factbook.db`: absolute path,
 four slashes in total after sqlite    
		`sqlite:///factbook.db`: path relative to current directory    
	*  (Windows)    
		`sqlite:///C:\\path\\to\\foo.db`: need to escape backlsashes, or    
		`r'sqlite:///C:\path\to\foo.db`: 
using a raw strnig    


**def get_table(self, name = None):**    
    returns pointer to table by name or list of names of all tables
    if None passed as argument. Creates new table if asked for non-existing name.


**def unify(self):**     
- updates tags table
- checks id contained in tag's tables for integrity with words table
- removes words with no tags attached

### Manage words ###
**def add_words(self, records):** 
   
Add records to the main `words` table in db. 'records' should be **dict** or list 
of dicts. Identical words will be updated (time may differ only).    

**def remove_by_id(self, words):**    
Remove words by given id. Argument should be list or single id.
 Be careful!    

**def remove_by_tag(self, tag):**    
Removes all id joined with given tag. Be very careful!    


**def remove_without_tag(self):**   
Remove words with no tags joined as there is no reference for them
 (python-style memory management ;)    

### Manage tags

**def join(self, word_list, tag_list):***
Adds words from the word_list (or a single word) to all tags
(possibly just one) from the tag_list, then automatically updates tags.   
You should treat tag-word relation as a connection, not as belongingness.

**def disjoin(self, word_list, tag_list):**    
Opposite to join. Removes all tag-word connections, then removes empty tag-tables.    

**def get_tag(self, name):**    
Returns tag from `tags` (in form of `SortedDict`) with the given name.

**def set_flag(self, name, flag):**    
Sets the value of the `flag` column in `tags`, using get_tag() to find tag by name.

**def set_readable(self, name):**    
Sets the value of the `readable` column (name of tag displayed in end-user interface) in `tags`, using get_tag() to find tag by name.

**def update_tags(self):**   
Updates tags table in db. Pointer under self.tags is still valid.    

###Search###
**def find(self, dic):**    
Returns list (even if zero or one found) of ids which match given parameters.

**def query_from_dict(self, dic, table="words", operator="AND"):**    
Generates SQL query (string) which following structure:    
    ``SELECT * FROM table    
    	WHERE key1=val1    
    	operator key2=val2 operator ...; ``      
	etc. Returns string which may be used in find(), but makes na actual query to the db.    

**def get_id_list(self):**    
Get id of every word in self.words in a list.    

**def get(self, _id):**    
        Quickly get word with given id.    

**def search_with_tags(self, tags):**    
Returns list of word's ids which match all tags given in the list.    
    
 
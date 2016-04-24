
## Tables
Our database consists of two constant tables: `words` and `tags`. First one is used to store all data connected with all types of words and translations in the whole dictionary. The second one lists all tag-names used to describe the content.
Moreover each ever tag used by editors generates it's own table (named after this tag) which stores ids of all words form `words` table connected with the given tag. If at some moment of time no words are marked with certain tag, it's table is dropped form database.    

##Content of `words` record


Each row of `words` is called a 'word'. Each word consists of several elements listed below:
* `base` \- this row specifies meaning of the word in native (also called 'from language') language of given list of words. This field is mandatory.    

* `trans` \- abbreviation of 'translation'. If this record is supposed to be a cross-language translation (eg. french-english word-list) here you should put the translation in foreign language (database uses utf-8 encoding, so don't worry about special characters). This field may be left empty.    

* `mono` \- abbreviation of 'monolingual definition'. If this record is supposed to be a quiz or monolingual (eg. english-english) wordlist, you should put the definition of `base` here. This field may be left empty.   
Please notice, that **at least one** of `trans` and `mono` fields has to be filled. You may also want to create word with both these filled for certain purposes.    

* `author` \- name of author of this db record. Should be unique. This field is mandatory.    

* `level` \- specifies difficulty level of this word and helps others recognise whenever it belongs to 'basic communication' or 'faith vocabulary' sections. Those are two main purposes of this database existence. See level specification page for more information.    

* `time` \- date and time when this word was submitted to the database. Generated automatically.


## Tags 
* przynależność do pewnej specyficznej grupy, np.:
 - słów związanych z sakramentami
 - elementów list, np. przykazań
 - dłuższych tekstów, np. modlitw w całości
* bliżej niezidentyfikowane elementy identyfikacji wewnętrznej
* metadane (np. oznaczenia braków)

## Necessary methods ##
OK
* dodaj słowo do tagu -> połącz słowo i tag
* wyświetl tagi słowa (brutalne wyszukiwanie po wszystkich tabelach)
* usuń tag ze słowa -> rozłącz
OK
* dodaj słowo do tagu -> połącz
* wyświetl słowa z danym tagiem
* usuń tag ze słowa -> rozłącz słowo i tag
OK: połącz:
`join(word_list, tag_list):    `
    `for tag in tag_list:`
        `for word in word_list:`
            `tag.add(word)`
OK: rozłącz:
```    disjoin(word_list, tag_list):    
	    for tag in tag_list:    
		    for word in word_list:    
			    if tag.has(word):    
				    tag.remove(word)``` 
OK				
napraw: unify(): #bunch of db operations
	- sprawdza powtarzające się tagi
	- sprawdza puste tagi
	- update tablicy tagów
	- sprawdza, czy ID z tagów istnieją

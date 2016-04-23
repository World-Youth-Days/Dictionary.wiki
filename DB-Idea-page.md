Welcome to the Dictionary wiki!

# Idea #
## How should it work ##

## Database structure ##
Projekt bazy danych:
* tabela na słowa (rekordy)
* tabela dla każdego utworzonego tagu
* spis wszystkich tagów

## Tags ##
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

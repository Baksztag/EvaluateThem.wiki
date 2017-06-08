# Dokumentacja Evaluate Them



## Baza Danych
    Do utworzenia bazy danych wykorzystano mySQL. 
    Przyjęto następującą konwencję nazewniczą:

### Nazwy tabel:
    Nazwa tabeli to liczba pojedyncza (nazwa dla pojedynczej encji, 
    dalej w dokumencie „liczba pojedyncza” to liczba pojedyncza jako 
    nazwa dla pojedynczej encji) np. Account (nie Accounts), bo tabela 
    składa się z wielu Account. Nazwy tabel pisane są z dużej litery, cammel-casem.
### Nazwy pól:
    Tabela posiadająca klucz główny ma nazwę „<nazwa tabeli>ID”
### Nazwy procedur:
    Nazwy procedur pisane są z dużej litery, cammel-casem. Rozróżniamy takie typy procedur w bazie:
    - Dodawanie do tabeli - procedury te dodają zawsze jedną encję do bazy. Mają prefix „Add”:
		„AddSomething”		(Something zawsze w liczbie pojedynczej)
    - Usuwanie z tabeli - usuwa dokładnie jedną encję z bazy. Mają prefix „Del”:
		„DelSomething”		(Something zawsze w liczbie pojedynczej)
    - Dostawanie wszystkich encji z tabeli - procedury te zwracają tabele z danymi
      o wszystkich encjach z tabeli. Prefix „Get”:
		„GetSomething”		(Something zawsze w liczbie mnogiej)
    - Dostawanie przefiltorwanych encji z tabeli - procedury te zwracają tabele z danymi o 
      spełniającymi pewne predykaty. Prefix „Get”:
	  „GetSomethingBySomeField”	(Something zawsze w liczbie mnogiej, SomeField w pojedynczej)
    - Ustawianie danych - procedury te ustawiają pewne pola pewnych encji. 
      Zawsze jedną encję naraz. Prefix „Set”. SomeField to pole do zmiany, Something to nazwa tabeli:
	 „SetSomeFieldInSomething”		(SomeField, Something zawsze w l. pojedynczej)
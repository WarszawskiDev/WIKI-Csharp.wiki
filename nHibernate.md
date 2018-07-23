### Sposoby tworzenia zapytań
---
* **SQL** (via CreateSQLQuery) - plain testem sql jak w ADO.NET -> ssie
* **HQL** - jakiś taki obudowany trochę ADO.NET, również plain textem sql (od ADO.NET to się chyba różni tym, że możesz do plain textowego sql-a wrzucać parametry jak do procedur w ADO.NET) -> ssie
* **LINQ to NHibernate** (/lambda) -> wiadomka
* **Criteria** - do przeszukiwania, sortowania, wyszukiwania po regexie jest zajebiste i jaram się w uj -> jednak ssie, bo nazwy kolumn piszemy plain textem
* **QueryOver** - naprawione Criteria. Teraz już jest obiektowe. Można robić .Where(x => x.name = 'dupa%') -> sztoss

### Sessions
> * Reprezentuje fizyczne połącznie z bazą
> * Powinien istnieć jak najkrócej, bo nie jest thread safe
> * Główną funkcją Session jest, create, read, and delete operations for instances of mapped entity classes.

**3 stany istnienia instancji**
> * **transient** - nowa instancja klasy, niepowiązana z Session i nie ma reprezentacji w bazie i nie ma nadanego jeszcze Idka prze nHibernate
> * **persistent** - jest połączona z sesją, posiada reprezentację w bazie, posiada identyfikator
> * **detached** − jak zamkniemy Session, to persistent instances zrobią się detached

**Metody interfejsu Session - te, ktore mi się przydadzą**
> * [pełen opis](https://www.tutorialspoint.com/hibernate/hibernate_sessions.htm)
> * **Transaction beginTransaction()** - rozpoczyna Unit of Work i zwraca powiązany obiekt transakcji
> * **cancelQuery()** - przerywa wykonanie obecnego query
> * **clear()** - czyści w pełni Session
> * **close()** - zamyka połączenie do bazy i czyści Session
> * **** - 
> * **** - 
> * **** - 


---
### Dokumentacje
[Świetna dokumentacja](https://www.tutorialspoint.com/hibernate/hibernate_criteria_queries.htm)
[Świetna dokumentacja v2](https://www.tutorialspoint.com/nhibernate/nhibernate_overview.htm)
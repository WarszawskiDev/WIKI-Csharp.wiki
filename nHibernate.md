### Sposoby tworzenia zapytań
---
* **SQL** (via CreateSQLQuery) - plain testem sql jak w ADO.NET -> ssie
* **HQL** - jakiś taki obudowany trochę ADO.NET, również plain textem sql (od ADO.NET to się chyba różni tym, że możesz do plain textowego sql-a wrzucać parametry jak do procedur w ADO.NET) -> ssie
* **LINQ to NHibernate** (/lambda) -> wiadomka
* **Criteria** - do przeszukiwania, sortowania, wyszukiwania po regexie jest zajebiste i jaram się w uj -> jednak ssie, bo nazwy kolumn piszemy plain textem
* **QueryOver** - naprawione Criteria. Teraz już jest obiektowe. Można robić .Where(x => x.name = 'dupa%') -> sztoss



###
[Świetna dokumentacja](https://www.tutorialspoint.com/hibernate/hibernate_criteria_queries.htm)
[Świetna dokumentacja v2](https://www.tutorialspoint.com/nhibernate/nhibernate_overview.htm)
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
> * **transient** - nowa instancja klasy, niepowiązana z Session i nie ma reprezentacji w bazie i nie ma nadanego jeszcze Idka prze nHibernate. Siedzi już w modelu, ale robi się persistent dopiero jak zwywołamy metodę Save() na context
> * **persistent** - jest połączona z sesją, posiada reprezentację w bazie, posiada identyfikator
> * **detached** − jak zamkniemy Session, to persistent instances zrobią się detached

**Metody interfejsu Session - te, ktore mi się przydadzą**
> * [pełen opis](https://www.tutorialspoint.com/hibernate/hibernate_sessions.htm)
> * **Transaction beginTransaction()** - rozpoczyna Unit of Work i zwraca powiązany obiekt transakcji
> * **cancelQuery()** - przerywa wykonanie obecnego query
> * **clear()** - czyści w pełni Session
> * **close()** - zamyka połączenie do bazy i czyści Session
> * **Serializable getIdentifier(Object object)** - zwraca wartość identyfikatora dla przekazanego obiektu, jeżeli znajduje się w sesji
> * **void delete(Object object)** - Usuwa instancję z datastore
> * **SessionFactory getSessionFactory()** - Pobiera SessionFactory otworzone przez sesję
> * **void refresh(Object object)** - Ponownie odczytuje stan instancji z bazy
> * **Transaction getTransaction()** - Pobiera transakcję powiązaną z połączeniem Session
> * **boolean isConnected()** - Sprawdza, czy Session jest nadal podłączone do bazy (zawsze open)
> * **boolean isDirty()** - Sprawdza, czy Session ma jakieś zmiany, które muszą zostać zsynchronizowane z bazą danych
> * **boolean isOpen()** - Sprawdza, czy Session jest nadal otwarte (może byc open, ale nie być connected)
> * **Serializable save(Object object)** - zapisuje dane do bazy. Zmienia z transient na persistent najpierw generując identyfikator. Zapisuje tylko główne entity i nie działa transakcyjnie. Generalnie ssie i lepiej jest używać zamiast tego flush()
> * **void saveOrUpdate(Object object)** - dobiera sobie save() lub update() w zależności, czy obiekt jest transient czy persistent
> * **void update(Object object)** - przy pomocy identyfikatora robi z instancji detached ponownie persistent

> * **flush()** - wrzuca persisting current session changes do bazy
> * **commit()** - używany przy transakcjach. Robi flush, potem zapisuje dokonane zmiany i zamyka transakcję
> * **rollback()** - używany przy transakcjach. wycofuje zmiany dokonane w transakcji

### Mapowanie obiektów na typ w bazie
[[tutaj]](https://www.tutorialspoint.com/hibernate/hibernate_mapping_types.htm)


### First/Second/Query level cache
[[tutaj]](https://www.tutorialspoint.com/hibernate/hibernate_caching.htm)

### Batch processing - jak używać i jak włączyć.
> Przydatne jak masz dużo insertów do bazy i dostajesz **OutOfMemoryException**
[[tutaj]](https://www.tutorialspoint.com/hibernate/hibernate_batch_processing.htm)

---
### Dokumentacje
* [Najlepsza posiadająca wszystko - koniecznie do przeczytania wolnym czasem](http://nhibernate.info/doc/nhibernate-reference/index.html)
* [Świetna dokumentacja](https://www.tutorialspoint.com/hibernate/hibernate_criteria_queries.htm)
* [Świetna dokumentacja v2](https://www.tutorialspoint.com/nhibernate/nhibernate_overview.htm)
**Wszystko w jednej DLL**
> dla mnie to zaleta :)

**Cache drugiego poziomu**
> Czyli cache wspólnego dla wszystkich kontenerów unit of work. Można do niego wczytać np. wszystkie słowniki, które nie zmieniają się przecież często podczas życia aplikacji. Pozwala to odciążyć bazę i zmniejszyć ruch między nią a aplikacją. W EF nie jest to chyba w ogóle możliwe do zaimplementowania (przez brak obiektu świadomego istnienia wszystkich kontekstów, odpowiednika ISessionFactory)

**Generowanie Identyfikatorów**
> Jeśli zapisujemy np. trzy powiązane ze sobą obiekty w ramach jednego UoW, to NHibernate wygeneruje trzy polecenia insert, a EF musi dodatkowo po każdym z nich zapytać bazę o ID nowo utworzonego obiektu, żeby móc je przypisać do klucza obcego następnie zapisywanego obiektu. To strata czasu i zbędny narzut wydajnościowy

**Generowanie guidów**
> Posiada sekwencyjny generator ID typu Guid. Generalnie id typu Guid sprawia problem pod tym względem, że jak jest losowe i za każdym insertem primary key, które jest zazwyczaj CLUSTERED jest przebudowywane i zajmuje to czas. MSSQL ma chyba po swojej stronie sekwencyjny generator ID typu Guid tak, że index nie musi być przebudowywany

**Batch insert**
> EF sam nie potrafi generować kluczy głównych, to i nie może generować wielu poleceń insert i wysłać je w pakiecie np. 100 na raz, tylko musi pojedyńczo

**Różne typy kolekcji**
> W EF właściwości kolekcji deklaruje się jako **ICollection<T>**. Nie można mieć listy, nie można mieć baga, nie można mieć tablicy, nie można mieć słownika. Tymczasem NHibernate pozwala na kolekcje będące implementacjami takich interfejsów:

> *System.Collections.Generic.ICollection<T>
> * System.Collections.Generic.IList<T>
> * System.Collections.Generic.IDictionary
> * System.Collections.Generic.ISet<T>
> * lub własnego implementującego: NHibernate.UserType.IUserCollectionType.

**EF próbuje udawać, że nie ma czegoś takiego jak baz i SQL**
> * EF próbuje ogarniać wszystko za nas i często ssie wydajnościowo przez to
> * nHibernate pozwalaja na definiowanie typów joinów, podzapytań, korzystanie z funkcji agregujących, nawet stosowanie having

**Zdarzenia**
> * NHibernate ofertuje ponad 20 zdarzeń: insert, update, load, delete, flush w wersji przed i po wykonaniu operacji, do tego zdarzenia dla kolekcji i właściwie wszystkich metod, które udostępnia ISession (np. SaveOrUpdate albo Merge). Dzięki temu wystarczy się podpiąć i wykonać jakąś logikę przed lub po operacji wykonanej przez biliotekę. Za pomocą zdarzeń pre* można też zastąpić domyślne zachowanie NHibernate
> * EF ma dwa zdarzenia

**Globalne filtry**
> * nHibernate pozwala na dodawanie globalnie jakiegoś filtru do zapytania o obiekt
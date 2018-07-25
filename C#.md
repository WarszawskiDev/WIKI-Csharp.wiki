# My set of refreshing answer and questions about c#.

## Modyfikatory i słówka kluczowe


**Wyjaśnij znaczenie sealed?**
> * sprawaia, że po klasie nie można dziedziczyć
> * sprawia, że metoda nie może zostać przesłonięta. Każda metoda z domysłu jest **sealed**. Jeżeli mamy metodę wirtualną (**virtual**) i chcemy, żeby przestała być **virtual** po którymś override, to robimy **sealed override**, dzięki czemu nie może ona być dalej przesłaniana.

**Do czego służy static?**
> * Modyfikator dostępu
> * Sprawia, że nie możemy utworzyć instancji klasy
> * Pozwala na odwoływanie się do metod i pól klasy bez konieczności tworzenia jej instancji
> * Sprawia, że wartości przechowywane w polach nim oznaczonych mają zawsze jedną, taką samą wartość
> * Zwykłe klasy mogą mieć metody/pola statyczne, ale nie są one dostępne na obiekcie, tylko na klasie
> * Klasa statyczna może mieć konstruktor (musi być jako static), ale służy on tylko do wypełnienia properties w niej zawartych i to tylko raz w momencie pierwszego odwołania do klasy statycznej
> * Po klasach statycznych nie można dziedziczyć
> * Klasa statyczna nie może dziedziczyć po niczym

**Co to jest konstruktor statyczny?**
> * Konstruktor klasy statycznej wywoływany tylko raz do zainicjalizowania jej początkowych wartości.
Wywoływany jest w momencie odwołania do klasy statycznej.

**internal**
> * Oznacza, że property, metoda, klasa lub cokolwiek innego może być dostępne jedynie z obecnego assembly (projektu/dllki).
> * Powinno być zawsze najczęściej jak to możliwe

**protected internal?**
Jak coś oznaczymy w ten sposób, to będzie to protected **lub** internal. Jest to wyjątek kiedy nie ma **&&**, tylko **||**

**constant**
> * Wartość nie może być zmieniana w trakcie działania programu. Musi być deklarowana przed kompilacją.

**readonly**
> * Wartość może być modyfikowana w trakcie działania programu w konstruktorze lub w czasie deklaracji.

**extern**
> * Deklaruje metodę, która jest zaimplementowana w zewnętrznej bibliotece. Często stosowany z **DllImport**

**Co to jest lock**
Lock służy do blokowania dostępu do bloku kodu jedynie dla jednego wątku. Zapis: **lock(object) {}**

**continue**
> * Porzuca obecną iterację pętli i przechodzi do kolejnej

**break**
> * wychodzi z pentli


## Parametry metod


**in**
> * mówi, że obiekt jest inicializowany przed wywołaniem funkcji. Jest to parametr tylko wejściowy

**out**
> * obiekt musi być zadeklarowany, ale zainicjowany może być dopiero w funkcji, dlatego tylko wychodzi z funckji

**ref**
> * mówi kompilatorowie, że obiekt jest initializowany przed wywołaniem funkcji, przez co wchodzi do funkcji już z wartościa i potem wychodzi z funckji z nową wartością


## Operatory


object **as** type
> * Rzutuje obiekt na typ/klasę
> * najpierw sprawdza, czy obiekt jest tego typu
> * Jak obiekt nie jest typu type, to zwraca null

**(type)object**
> * Rzutuje obiekt na typ/klasę
> * Jak obiekt nie jest typu type, to zwraca InvalidCastException

**is**
> * Sprawdza, czy obiekt jest danego typu. Porównuje obiekt z typem. Zwraca **boolean**

**??**
> * Może być stosowany z nullable types i reference types.
> * **variable = A ?? B** Jeżeli nie jest nullem, to variable przyjmie A, a jak A jest nullem, to variable przyjmie wartość B


## Typy


**Array**
> * Array, to inaczej tablica
> * Przechowuje wartości jednego typu
> * Ma z góry ustalony rozmiar
> * Jest bardzo wydajna, bo jej elementy ułożone są po koleji w pamięci
> * Może być wielowymiarowa

**ArrayList**
> * Może przchowywać wartości różnych typów
> * Nie ma określonego rozmiaru
> * Jest wolniejsza bo jej elementy są rozrzucone po pamięci
> * Nie może być wielowymiarowa

**Jagged Arrays(Tablica tablic)**
> * Tablica której elementami są inne tablice

**Value types(Typy wartościowe)**
> * Składowane są na stosie (**stack**)
> * Występują: bool, byte, char, decimal, double, enum, float, int, long, sbyte, short, struct, uint, ulong, ushort

**Reference Types(Typy odwołań/Typy referencyjne)**
> * Składowane są na stercie (**heap**)
> * Występują: class, delegate, dynamic, interface, object, string

**Generyczne**
> * Sprawiają, że kod jest bardziej reużywalny
> * Zapisujemy je w nawiasach trójkątnych <T>
> * Namepsace System.Collections -> System.Collections.Generic

**Hashtable**
> * Może przechowywać rózne typy
> * Wszystko po wrzuceniu zamienia się na object
> * Elementy dostępne są po kluczu

**Dictionary**
> * Trzyma elementy jednego typu
> * Elementy dostępne są po kluczu

**Typy Anonimowe**
> * Są to typy bez narzuconej z góry struktury
> * Tworzymy jest w taki sposób var test = new { Prop1 = "aa", Prop2 = 1 }

**collection types (Typy kolekcji)**
> - Dictionary
> - Sorted Dictionary
> - List
> - SortedList
> - LinkedList
> - HashSet
> - SortedSet
> - Stack (kładzie na górę, zdejmuje z góry)
> - Queue (kładzie na górę, zdejmuje z dołu)
> - ArrayList
> - Bit Array
> - HashTable


## Zarządzanie pamięcią i obiektami


**using**

> * using wykorzystywany jest do automatycznego zwalniania zasobu po wyjściu z niego
> * jak w suingu poleci exception, to zasoby są również zwalniane
> * obiekt w usingu nie może być modyfikowany ani nadpisywany

**dispose**
> * dispose służy do zwalniania zasobów niezarządzalnych
> * Implementuje interfejs IDisposable
> * Może być wywoływany ręcznie

**finalizer (destruktor)**
> * Wywoływany jest przez garbage collector i tylko przez garbage collector przed usunięciem obiektu z pamięci
> * Może być modyfikowany
> * Generalnie lepiej go nie modyfikować bez dokładnej wiedzy jak działa bo można zrobić loca na pamięci
> * Nie może być wywoływany ręcznie z poziomu kodu
> * Tworzymy go w taki sposób ~Car() { }

**Circural reference (Odwołanie cykliczne)**
> * Odwołanie cykliczne
> * Obiekt A ma referencję do B, a B do A
> * Obchpdzomy poprzez dodanie interfejsu

**Boxing**
> * Jest to proces konwersji z value type na reference type

**Unboxing**
> * Konwersja typu referencyjnego na typ wartościowy

**Czym jest Wątek(Thread)**
> * Wątek to tak jakby część uruchomienia programu
> * W obrębie procesu możemy mieć wiele wątków
> * Wątki mogą dzielić między sobą pamięć
> * Synchroniczna apka webowa ma jeden wątek per request

**Stany wątków**
> * Unstarted
> * Ready
> * Not Runnable
> * Dead

**Metody i pola wątku**
 > * CurrentCulture
 > * CurrentThread
 > * CurrentContext
 > * IsAlive
 > * IsThreadPoolThread
 > * IsBackground
 > * Priority

**Zasoby niezarządzalne**
> * strumienie do plików
> * połączenia z socketami
> * połączenie z bazą danych


## Delegaty


**Co to jest delegat?**
> * Delegat to jest taki wskaźnik na funkcje. Trzyma referencję do metody. W C++ podobny mechanizm to wskaźniki.
> * Delegaty są type safe. Przechowują określony typ funkcji (parametry wejściowe/wyjściowe)
> * Delegat ma określony typ danych wejściowych i wyjściowych

**Typy delegatów**
> * Single - przypięta jedna metoda
> * Multicast - przypięta więcej niż jedna metoda do delegata
> * Generic - Delegaty generyczne. Po kilkanaście przeciążeń

**Delegaty generyczne**
> * **Func** - przyjmuje parametry wejściowe (maksymalnie 17), zwraca wartość
> * **Action** - przyjmuje parametry wyjściowe, nie zwraca wartości (void)
> * **Predicate** - przyjmuje jeden parametr wejściowy, zwraca **boolean**

**Wywoływanie funkcji podpiętych pod delegat**
> * **Invoke()** - synchronicznie
> * **BeginInvoke()** - asynchronicznie
> * Można też normalnie jak zwykłą funkcję

**Podpinanie/odpinanie kolejnych metod pod delegat**
> * **+=** / **-=**

**Zastosowanie delegatów**
> * Callback Mechanism - wywoływanie kodu przekazywanego do metody jako kod
> * Asynchronous Processing
> * Abstract and Encapsulate method
> * Multicasting
> * Ukrywanie metod (Hermetyzacja)
> * Multicasting -> wywoływanie wielu rzeczy na raz


## Metody i klas wbudowane


**StringBuilder**
> * Służy do tworzenie stringa.
> * Jest to taki **mutable** string.
> * Możemy na nim operować, usuwać, dodawać, wstawiać, podmieniać znaki
> * Nie można po nim dziedziczyć

**System.Array.Clone()**
> * Tworzy nową tablicę z płytką kopią obiektów (ta sama referencja)

**System.Array.CopyTo()**
> * Kopiuje do istniejącej tablicy, równiez płytko (ta sama referencja)


## Obsługa błędów


**Kiedy w bloku try lub try catch nie wchodzimy do sekcji final
> * Nigdy. Do sekcji final wchodzimy zawsze.

**throw ex vs throw
> * **throw ex** przekazuje dalej stack trace
> * **throw** rzuca nowym stack trace

**Wymień główne typy błędów c#**
> * Compile time errors
> * Run time errors
 
**Jak damy return w bloku try, to finally i tak się wywoła?**
> Tak


## Testowanie


**Typy testów jednostkowych**
> * Positive
> * Negative
> * Exception


**Typy testów jednostkowych**
> * Positive
> * Negative
> * Exception


## Atrybuty

> !!!DOCZYTAJ KONIECZNIE!!!


## Eventy

> !!!DOCZYTAJ KONIECZNIE!!!


## Object.ReferenceEquals()
> sprawdza, czy dwie referencje odwołują się do tego samego obiektu

## Pozostałe


**Wyjaśnij co to jest namespace**
> * Namespace w c# jest to taki kontener na klasy. Używamy ich do grupowania klas w kontenery.
> * Słówko **using** pozwala na użycie namespace w innym namespace.
> * Jest to swego rodzaju hermetyzacja, bo ukrywa :)

**Czy da się ukryć metodę nie wirtualną?**
> * Nie, ale można ja przesłonić poprzez słówko kluczowe **new** przed nazwą

**Czy można przesłonić metodę **private virtual?**
> * Nie, bo nie jest widoczna

**Co oznacza assembly?**
> * Assembly, to projekt (.csproj/dllka)

**Copy constructor**
> * Jest to konstruktor przyjmujący obiekt takiego samego typu jak klasa w której jest zawarty
> * Słóży do tworzenie nawej instancji klasy na podstawie istniejącego obiektu tej samej klasy

**Czym sa indeksery**
> * Indeksery zapewniają dostęp do List taki jak do Tablic, czyli po indeksie
> public T this[int t] { get { return myArr[t]; } set { myArr[t] = value; } } myArr - **pole** klasy

**IEnumerable**
> * najpierw pobiera wszystkie dane z serwera do pamięci aplikacji i dopiero potem je filtruje
> * przez to, że pobiera wszystko, to trochę zaśmieca pamięć
> * jest wolniejszy od IQueryable
> * generalnie jak poruszamy się na danych w obrębie pamięci, to IEnumerable jest okej. Jak pytamy bazę, to zawsze używajmy IQeryable
> * z domysłu można po nim chodzić pętlą foreach
> * pobiera element po elemencie, a nie całą kolekcję na raz
> * jeśli nie potrzebujesz pobrać wszystkich elementów jednocześnie, tylko w momencie gdy chcesz je wykorzystać, to jest lepsze

**IQueryable**
> * najpierw filtruje dane po stronie serwera, dopiero potem wysyła je do klienta
> * nie można po nim chodzić pętlą foreach, ale wystarczy użyć metody GetEnumerator() i już można
> * zawsze używajmy jak piszemy zapytania do bazy

**ICollection**
> * dziedziczy z **IEnumerable**, nie można odwoływać się po indexach
> * służy do list obiektów po których chcemy iterować i je modyfikować, usuwać, dodawać do kolekcji

**IList**
> * implementuje ICollection. Dodaje mozliwość odwoływania się po indexach, dzięki czemu możemy obiekty trzymać w pewnej ustalonej kolejności. Sortować itp. itd.
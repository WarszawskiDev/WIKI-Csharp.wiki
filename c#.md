# Our set of refreshing answer and questions, to help me make my knowledge about c# up to date.

## Modyfikatory dostępu

### Wyjaśnij znaczenie sealed?
> * sprawaia, że po klasie nie można dziedziczyć
> * sprawia, że metoda nie może zostać przesłonięta. Każda metoda z domysłu jest **sealed**. Jeżeli mamy metodę wirtualną (**virtual**) i chcemy, żeby przestała być **virtual** po którymś override, to robimy **sealed override**, dzięki czemu nie może ona być dalej przesłaniana.

### Do czego służy static?
> * Modyfikator dostępu
> * Sprawia, że nie możemy utworzyć instancji klasy
> * Pozwala na odwoływanie się do metod i pól klasy bez konieczności tworzenia jej instancji
> * Sprawia, że wartości przechowywane w polach nim oznaczonych mają zawsze jedną, taką samą wartość
> * Zwykłe klasy mogą mieć metody/pola statyczne, ale nie są one dostępne na obiekcie, tylko na klasie
> * Klasa statyczna może mieć konstruktor (musi być jako static), ale służy on tylko do wypełnienia properties w niej zawartych i to tylko raz w momencie pierwszego odwołania do klasy statycznej
> * Po klasach statycznych nie można dziedziczyć
> * Klasa statyczna nie może dziedziczyć po niczym

### Co to jest konstruktor statyczny?
> * Konstruktor klasy statycznej wywoływany tylko raz do zainicjalizowania jej początkowych wartości.
Wywoływany jest w momencie odwołania do klasy statycznej.

### Czym jest modyfikator dostępu protected internal?
Jak coś oznaczymy w ten sposób, to będzie to protected **lub** internal. Jest to wyjątek kiedy nie ma **&&**, tylko **||**

## Typy
## Do czego kompilowany jest C#?
> Do **CLR** - Common Language Runtime

## Zarządzanie pamięcia
> Źródła
> [Garbage collector](https://docs.microsoft.com/en-us/dotnet/standard/garbage-collection/fundamentals)

> * Garbage collector działa na oddzielnym wątku
> * Liczy generacje obiektów (liczba przetrwanych czyszczeń)

### Jak działa?
> * Jedną z metod czyszczenia pamięci jest badanie, czy do obiektu nadal jest referencja
> * Musi być też jakaś inna która wie, że obiekty z referencjami wzajemnymi już nie są potrzebne

### Skąd GC wie, że obiekt nadal żyje
> * **Stack roots** - zmienne stosu zapewniane przez kompilator
> * **Garbage collection handles** - uchwyty, które wskazują zarządzane obiekty. Przydziela je użytkownik lub CLR
> * **Static Data** - obiekty statyczne, które mogą odwoływać się do innych obiektów

### Wywoływany jest gdy
> * Systemowi brakuje pamięci
> * Gdy obiektów na stercie zarządzalnej jest za dużo
> * Po wywołaniu metody GC.Collect(), ale nie jest ona potrzebna tak naprawdę. Używa się jej do testów lub w sytuacjach wyjątkowych
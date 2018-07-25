# C# 6
---
* 1 . Initializer dla auto-properties
> public string X { get; set; } = "DefaultValue";

* 2 . Możliwość użycia dyrektywy using dla składowych statycznych
> using static System.Console;

* 3 . Dictionary initializer
> new Dictionary<string, int>() {["keyA"] = 1,["keyB"] = 2,["keyC"] = 3};

* 4. Property expressions - get przy pomocy lambdy
> public double Pow => Math.Pow(2, 10);

* 5 . Method expressions - można pisać proste zwrotki z metod przy pomocy lambdy
> public  double GetPower(int x, int y) => Math.Pow(x, y);

* 6 . Null-conditional operator
> zamiast if (test != null) {name = test.name} robimy name = test?.Name

* 7 . Await w blokach catch i finally
> fajnie

* 8 . Exception filters - słówko kluczowe when
> catch (CustomException exc) when(exc.Message == "")

* 9 . Nameof expressions - umożliwia pobranie nazwy
> nameof(somethink)

---
# C# 7
---

* 1 . Lokalne funkcje wewnątrz metody
>

* 2 . Binary literals - można pisać liczby binarnie
> np. zamiast int a = 9 piszemy int a = 0b1001

* 3 . Digit separators - można zapisywać duże liczby stosując odstępy _
> int a = 1_000_000;

* 4 . Pattern Matching - wydobywa wartość z parametru, jeżeli jest on określonym typem
> var s1 = word is string x ? x : "not a string";

* 5 . Static main
> metoda main statyczna

* 6 . Krotki
> Touple
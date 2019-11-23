# count, sum, avg

**intro:**
korzystamy z testowej bazki tutaj (dostępna online z przeglądarki) https://www.w3schools.com/sql/trysql.asp?filename=trysql_op_in

dostępne w niej tabelki to:

```
Tablename	Records
Customers	91
Categories	8
Employees	10
OrderDetails	518
Orders	        196
Products	77
Shippers	3
Suppliers	29
```

przed każdym urcuhomieniem komendy na wszelki wypadek kliknij przycisk **Restore Database**

przeczytaj krtókie wprowadzenie do komend COUNT, SUM, AVG z https://www.w3schools.com/sql/sql_count_avg_sum.asp
a następnie rozwiąż poniższe zadanka. Umieść w komentarzu odpowiedź.

**zadanie przykładowe**

ile pracowników ma firma

**rozwiązanie:**
zakładamy, że informacje na temat pracowników są w tabeli `employee`
zakładamy, że jeden rekord (wiersz w bazie) to unikalny pracownik
potrzebujemy zatem policzyć wszystkie rekordy w tej tabeli.
w tym celu wykonujemy komende:

`select count(*) from employees;`
poniżej znajduje się wynik `10` przeklejam w komentarzu komendę i wartość wyniku.


**zadanie 1.1**

policz wartość zamówień


**zadanie 1.2**

sprawdź liczbę dostawców


**zadanie 1.3**

sprawdź ile średnio kosztuje produkt w tej firmie


**zadanie 1.4**

jaka była śrendia wartość zamówienia w tej firmie
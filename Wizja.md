| Data  | Wersja | Opis                                                  | Autor         |
| ------|--------|-------------------------------------------------------|---------------|
| 23.04 | 0.1    | Szablon z uzupełnionym początkiem                     | Karolina Mura |
| 24.04 | 0.2    | Problem, użytkownik, wymagania                        | Kamil Kurp    |
| 25.04 | 0.3    | Zmiana opisu, dodanie nowych wymagań i analizy ryzyka | Karolina Mura |
| 24.04 | 0.4    | Opisy gier                                            | Kamil Kurp    |

### 1. Wstęp
Celem niniejszego dokumentu jest ogólne nakreślenie i scharakteryzowanie wymagań stawianych systemowi ze względu na jego przeznaczenie i sposób użycia, a także określenie najważniejszych założeń jego realizacji. Wszelkie decyzje implementacyjne nie są tu podejmowane i opisane zostaną w następnych dokumentach. 

**1.1 Słownik**

| Pojęcie | Definicja                                                                    |
| --------|------------------------------------------------------------------------------|
|gracz    |osoba rozwiązująca zadania w systemie                                         |
|system   |infun, system webowy do rozwiązywania zadań w czasie rzeczywistym             |
|gra      |zadanie, składowa systemu, umożliwia zdobycie punktów przez użytkownika-gracza|

**1.2 Odnośniki**
* [Jigsaw Puzzle](https://github.com/tsi/puzzled) - implementacja układanki możliwej do wykorzystania jako zadanie

### 2. Opis problemu

Problem: potrzebne są gry, w których wielu graczy może rywalizować o punkty

Przyczyna: gry mają na celu zabawić uczestników i wybrać z nich najlepszych graczy

Rozwiązanie: implementacja gier z jasnym systemem punktacji, które pozwalają na jednoczesną rywalizację wielu graczy

### 3. Opis użytkownika i zewnętrznych podsystemów

Użytkownikiem jest gracz, który grając zdobywa punkty. System będzie wchodził w współpracę z sewerem, który będzie serwował gry różnym graczom i oczekiwał przekazania ich wyników.

### 4. Opis produktu 

Produkt obejmuje cztery gry, które będą mogły zostać wykorzystane przez system: 2048, tetris, układanka, wieże Hanoi.
Każda z tych gier będzie bazowała na istniejącej implementacji w języku JavaScript, która zostanie dostosowana do komunikacji z serwerem. Gry będzie można rozgrywać na różnych poziomach trudności - będą one zależały od parametrów specyficznych dla każdej z gier. 

Wynikiem dla każdego z zadań będzie liczba z zakresu [0-1] (0 - porażka, 1 - wygrana /najlepszy możliwy wynik), którą otrzymuje serwer jako informację zwrotną. 
Ponadto wszystkie gry powinny mieć spójną szatę graficzną i prosty interfejs graficzny.

**4.1 2048 - opis**

Celem gry jest takie przesuwanie i łączenie pojawiających się na planszy klocków, aby utworzyć klocek z liczbą 2048. Za każde połączone klocki gracz uzyskuje punkty.

Poziom trudności będzie określony poprzez odpowiednio dużą ilość punktów do zdobycia.

**4.2 Tetris - opis**

Gracz będzie miał do rozegrania tradycyjną wersję gry tetris, gdzie klocki różnych kształtów spadają w dół kierowane przez gracza. Ułożenie całego rzędu kafelków powoduje jego zniknięcie i uzyskanie punktów przez gracza.

O poziomie trudności będzie decydowała szybkość spadania klocków.

**4.3 Układanka - opis**

Użytkownikowi zostaną wyświetlone kawałki układanki, które po ułożeniu utworzą jakąś grafikę. Kawałki można ze sobą łączyć przeciągając je między sobą. Gracz wygrywa, gdy ułoży całą układankę. 

Poziom trudności będzie uzyskiwany przez skonfigurowanie liczby elementów do ułożenia i ew. wybranie odpowiedniego obrazka (np. grafika z dużą ilością jednego koloru byłaby dla wyższych poziomów trudności). Grafika źródłowa może być wybrana z jakiejś gotowej puli grafik umieszczonej na serwerze. 

**4.4 Wieże Hanoi - opis**

Użytkownikowi zostają wyświetlone trzy słupki, na lewym jest umieszczona określona liczba krążków, pozostałe są puste. Gracz może przeciągać krążki między słupkami, jednak tylko w taki sposób, aby mniejsze krążki były umieszczane na większych. Wygrywa, kiedy wszystkie krążki zostaną przeniesione na prawy słupek. 

Poziom trudności będzie uzyskiwany poprzez wybranie odpowiedniej liczby krążków. 
 
### 5. Wymagania funkcjonalne i ich priorytety
| Wymaganie                              | Priorytet  |
|----------------------------------------|------------|
| systemy punktacji gier                 |     9      |
| określone poziomy trudności            |     7      |
| komunikacja z serwerem                 |     9      |
| prosty interfejs graficzny, brak menu  |     6      |
| elementy gry - kolorowe, tło - białe   |     5      |
| krótka instrukcja u góry gry           |     6      |

### 6. Inne wymagania dotyczące produktu
- działanie w przeglądarce w systemie Android
- w gry można grać na ekranie dotykowym
- szybkie działanie gier
- brak zależności w Internecie

### 7. Wstępna analiza ryzyka
| Zagrożenie                                                        | Prawdopodobieństwo | Skutki |
|-------------------------------------------------------------------|--------------------|--------|
| Błędy przy przekazywaniu wyników gry do serwera                   | 5                  | 9      |
| Brak implementacji bazowej, która byłaby możliwa do wykorzystania | 1                  | 7      |
| Poziomy trudności źle dobrane do potrzeb systemu                  | 3                  | 5      | 

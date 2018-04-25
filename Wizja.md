| Data  | Wersja | Opis                                                  | Autor         |
| ------|--------|-------------------------------------------------------|---------------|
| 23.04 | 0.1    | Szablon z uzupełnionym początkiem                     | Karolina Mura |
| 24.04 | 0.2    | Problem, użytkownik, wymagania                        | Kamil Kurp    |
| 25.04 | 0.3    | Zmiana opisu, dodanie nowych wymagań i analizy ryzyka | Karolina Mura |

### 1. Wstęp
Celem niniejszego dokumentu jest ogólne nakreślenie i scharakteryzowanie wymagań stawianych systemowi ze względu na jego przeznaczenie i sposób użycia, a także określenie najważniejszych założeń jego realizacji. Wszelkie decyzje implementacyjne nie są tu podejmowane i opisane zostaną w następnych dokumentach. 

**1.1 Słownik**

| Pojęcie | Definicja                                                                |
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
Każda z tych gier będzie bazowała na istniejącej implementacji w języku JavaScript, która zostanie dostosowana do komunikacji z serwerem. Gry będzie można rozgrywać na różnych poziomach trudności - będą one zależały od parametrów specyficznych dla każdej z gier:
* układanka - liczba elementów, 
* wieże Hanoi  - liczbę krążków.

Wynikiem dla każdego z zadań będzie liczba z zakresu [0-1], którą otrzymuje serwer jako informację zwrotną. 
Ponadto wszystkie gry powinny mieć spójną szatę graficzną i prosty interfejs graficzny.
 
### 5. Wymagania funkcjonalne i ich priorytety
- systemy punktacji gier
- określone poziomy trudności
- komunikacja z serwerem
- prosty interfejs graficzny, brak menu
- elementy gry - kolorowe, tło - białe
- u góry strony umieszczona krótka instrukcja

### 6. Inne wymagania dotyczące produktu
- działanie w przeglądarce w systemie Android
- w gry można grać na ekranie dotykowym
- szybkie działanie gier
- brak zależności w Internecie

### 7. Wstępna analiza ryzyka
| Zagrożenie                                                                | Prawdopodobieństwo | Skutki |
|---------------------------------------------------------------------------|--------------------|--------|
| Nieistnienie implementacji bazowej, która byłaby możliwa do wykorzystania | 1                  | 8      |
| Możliwe poziomy trudności nie są właściwie dobrane do potrzeb systemu     | 2                  | 5      | 

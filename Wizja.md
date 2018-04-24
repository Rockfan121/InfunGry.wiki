| Data  | Wersja | Opis                              | Autor         |
| ------|--------|-----------------------------------|---------------|
| 23.04 | 0.1    | Szablon z uzupełnionym początkiem | Karolina Mura |
| 24.04 | 0.2    | Problem, użytkownik, wymagania    | Kamil Kurp    |

### 1. Wstęp
Celem niniejszego dokumentu jest ogólne nakreślenie i scharakteryzowanie wymagań stawianych systemowi ze względu na jego przeznaczenie i sposób użycia, a także określenie najważniejszych założeń jego realizacji. Wszelkie decyzje implementacyjne nie są tu podejmowane i opisane zostaną w następnych dokumentach. 

**1.1 Słownik**

| Pojęcie | Definicja                                                                |
| --------|--------------------------------------------------------------------------|
|gracz    |osoba rozwiązująca zadania w systemie                                     |
|system   |infun, system webowy do rozwiązywania zadań w czasie rzeczywistym         |
|zadanie  |gra, składowa systemu, umożliwia zdobycie punktów przez użytkownika-gracza|

**1.2 Odnośniki**
* [Jigsaw Puzzle](https://github.com/tsi/puzzled) - implementacja układanki możliwej do wykorzystania jako zadanie

### 2. Opis problemu

Problem: potrzebne są gry, w których wielu graczy może rywalizować o punkty

Przyczyna: gry mają na celu zabawić uczestników i wybrać z nich najlepszych graczy

Rozwiązanie: implementacja gier z jasnym systemem punktacji, które pozwalają na jednoczesną rywalizację wielu graczy

### 3. Opis użytkownika i zewnętrznych podsystemów

Użytkownikiem jest gracz, który grając zdobywa punkty. System będzie wchodził w współpracę z sewerem, który będzie serwował gry różnym graczom i oczekiwał przekazania ich wyników.

### 4. Opis produktu 
Tworzone produkty mają być częścią systemu infun. W systemie tym będzie można tworzyć zawody, w których będą brali udział gracze. Graczom zostaną przydzielone zadania do rozwiązania, m.in.: tetris, 2048, układanka, wieże Hanoi. 
Produkty udostępnią je poprzez wykorzystanie istniejących implementacji tych gier. Zapewnią również mechanizmy umożliwiające korzystanie z gier przez system infun.
 
### 5. Wymagania funkcjonalne i ich priorytety
- systemy punktacji gier
- określone poziomy trudności
- komunikacja z serwerem

### 6. Inne wymagania dotyczące produktu
- działanie w przeglądarce w systemie Android
- w gry można grać na ekranie dotykowym
- szybkie działanie gier

### 7. Wstępna analiza ryzyka



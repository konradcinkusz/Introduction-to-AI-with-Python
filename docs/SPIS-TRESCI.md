# Introduction to AI with Python — spis treści (szkic)

> **Status:** szkic do dyskusji · **Zakres:** tylko struktura, bez treści rozdziałów.
> Książka jest niezależnym, autorskim podręcznikiem. Układ tematyczny śledzi popularny
> kurs wprowadzający (wyszukiwanie → wiedza → niepewność → optymalizacja → uczenie →
> sieci neuronowe → język), ale tekst, przykłady i kod mają być napisane od nowa.
> Kolumna „Matematyka" wskazuje programy siostrzanej książki
> *Mathematics from Zero for the AI Engineer* (numery wg jej `tools/programs.json`).

## Część wstępna

| | Tytuł | Zawartość |
|---|---|---|
| — | Jak używać tej książki | pętla „pytanie → odpowiedź", co uruchamiać, jak czytać wyniki |
| — | Wstęp | czym jest agent, czym jest problem AI, czego książka *nie* obejmuje |
| U0 | Agenci, stany i Python, którego potrzebujemy | pętla agenta; stan/akcja/przejście/koszt; `dataclass`, typy, `heapq`; deterministyczna losowość; policzenie przestrzeni 8-puzzle |

## Część główna

| Rozdział | Tytuł | Sekcje (propozycja) | Laboratorium | Matematyka |
|---|---|---|---|---|
| U1 | Wyszukiwanie | problem jako graf · BFS/DFS · koszt jednolity · heurystyki, A* · dopuszczalność · gry: minimax, alfa-beta | labirynt, 8-puzzle, kółko i krzyżyk | P13, P12 |
| U2 | Wiedza | logika zdań · model i entailment · wnioskowanie · CNF i rezolucja · DPLL / SAT · rachunek predykatów (zarys) | zagadki rycerzy i łotrów, rozwiązywacz SAT | P14, F10 |
| U3 | Niepewność | prawdopodobieństwo i Bayes · sieci bayesowskie · wnioskowanie dokładne i przez próbkowanie · łańcuchy Markowa · HMM | sieć deszcz/zraszacz, filtr HMM | P23, P24, P28 |
| U4 | Optymalizacja | przeszukiwanie lokalne · minima lokalne · symulowane wyżarzanie · programowanie liniowe · CSP: propagacja i heurystyki | n-hetmanów, komiwojażer | P19, P22 |
| U5 | Uczenie maszynowe | nadzorowane / nienadzorowane / ze wzmocnieniem · k-NN · perceptron · regresja · przeuczenie i zbiór testowy · k-średnich · Q-learning | zbiór „dwa księżyce", korytarz Q-learning | P26, P27, P20 |
| U6 | Sieci neuronowe | od perceptronu do MLP · propagacja wsteczna · sprawdzanie gradientu · splot · regularyzacja | XOR od zera, splot na obrazku | P15, P16, P18 |
| U7 | Język | tokeny i n-gramy · perplexity · gramatyki bezkontekstowe · naiwny Bayes · wektory słów · uwaga i transformer (zarys) | model bigramowy, parser CYK, uwaga „na papierze" | P29, P30, P32 |
| U8 | Złożenie w całość | ewaluacja uczciwa · dane i uprzedzenia · bezpieczeństwo · jak czytać prace i wyniki | projekt końcowy | P34, P33 |

## Dodatki

| | Tytuł |
|---|---|
| A | Odpowiedzi do zadań |
| B | Słownik pojęć (PL ↔ EN) |
| C | Indeks kodu i wartości liczbowych (generowany) |
| D | Dalsza lektura |
| E | Instalacja i środowisko (Python, venv, uruchamianie testów) |

## Wzorzec rozdziału (do zatwierdzenia)

1. Lista efektów („po tym rozdziale potrafisz…").
2. Ramki: krótkie kroki z pytaniem i odpowiedzią — jak w książce o matematyce.
3. Pułapka (błędne przekonanie, które czytelnik najpierw popełnia).
4. Ramka „Gdzie to występuje w AI" — tylko konkretny system i konkretna linia, inaczej zwykły tekst.
5. Listing z prawdziwej sesji REPL (generowany, nie pisany ręcznie).
6. Podsumowanie, zadania testowe, zadania dodatkowe.

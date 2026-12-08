# Propozycje wyjściowe

Krótka lista decyzji do potwierdzenia, zanim powstanie jakakolwiek treść.
Każda ma rekomendację i uzasadnienie (standard P14: zapisujemy *dlaczego*).

## 1. Zakres i pozycjonowanie
- **Rekomendacja:** samodzielna książka praktyczna, nie transkrypcja kursu. Wspólna jest
  kolejność tematów; przykłady, zadania i kod — własne.
- **Dlaczego:** unikamy kopiowania cudzych materiałów i problemów licencyjnych; tytuł
  i okładka wskazują na kurs, więc w książce umieszczamy jasną informację o niezależności.
- **Otwarte:** czy okładka może zawierać znaki kursu (do sprawdzenia warunków).

## 2. Język
- **Rekomendacja:** najpierw angielski (tytuł i okładka są angielskie), polska edycja
  później z tego samego pnia, jak w książce o matematyce (`\booklang`).
- **Alternatywa:** wersja polska pierwsza — szybsza dla Ciebie, ale odwraca kolejność
  względem istniejącego projektu.

## 3. Format i narzędzia
- **Rekomendacja:** LaTeX → PDF, jeden pień źródeł, PDF budowany w CI i dołączany do
  wydania, nigdy nie commitowany (standard research-documentation).
- Preambuła książki jako **jeden plik wejściowy**, nie kopia bloku (żeby uniknąć dryfu).
- Diagramy: Mermaid jako jedno źródło, wywoływane po slugu.

## 4. Zasady przejęte z książki o matematyce
| Zasada | Skutek dla tej książki |
|---|---|
| Każda liczba jest policzona, nie zapamiętana | skrypty w `code/` zapisują wartości, tekst je tylko wczytuje; CI wykrywa dryf |
| Listingi konsolowe pochodzą z prawdziwego uruchomienia | generator sesji REPL zamiast ręcznie wpisanych przykładów |
| Mierzymy, zamiast twierdzić | porównania algorytmów podajemy jako zliczone węzły/próby; asercje dotyczą *kolejności*, nie magnitud |
| Pułapki wywołujemy, zanim je nazwiemy | ramka pułapki po pytaniu, nie ostrzeżenie przed nim |
| Brak twierdzeń o samej książce bez sprawdzenia | żadnych tabel „ile rozdziałów/programów" w prozie |

## 5. Biblioteka towarzysząca `aikit`
- **Rekomendacja:** czysta biblioteka standardowa Pythona, jeden moduł na rozdział,
  testy `unittest`, deterministyczny generator liczb losowych (niezależny od wersji Pythona).
- **Dlaczego:** czytelnik nie instaluje niczego przed U1; liczby w książce są
  powtarzalne na każdej maszynie.
- **Stan:** prototyp (8 modułów, 42 testy zielone, skrypty liczące dla U0–U5) istnieje
  i można go dołączyć na życzenie — świadomie nie jest częścią tego szkicu.

## 6. Dopasowanie do standardów architektury
| Standard | Zastosowanie |
|---|---|
| P14 — dokumentacja zapisuje rozumowanie | ten plik + `docs/DECYZJE.md` (ADR) |
| REPO-BASELINE | `.gitignore` (LaTeX), `.editorconfig`, CODEOWNERS, dependabot, szablony PR, skan sekretów w pre-commit i CI |
| research-documentation | każda liczba prześledzalna; reprodukcja jako komenda (`make numbers`) |
| `.claude/settings.json` | deklaracja przyjęcia standardów (marketplace `architecture-standards`) |
| Zasady P1–P13, P15 (usługi, Fly.io, Aspire…) | **nie dotyczą** — książka nie jest systemem usługowym; zapis „N/A z powodem" w `docs/BASELINE-COMPLIANCE.md` |

## 7. Pytania do Ciebie
1. Odbiorca: inżynier oprogramowania uczący się AI, czy student bez doświadczenia w Pythonie?
2. Głębokość: 8 rozdziałów jak wyżej, czy mniej (np. bez U2 lub bez języka)?
3. Dystrybucja: PDF za darmo (jak książka o matematyce), czy także tom KDP?
4. Czy rozdział U8 („Złożenie") ma być w pierwszej wersji, czy później?

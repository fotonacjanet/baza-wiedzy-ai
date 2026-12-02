---
tytul: "Prompt z dyktowania: uporządkuj to, co powiedziałem na głos"
rodzaj: prompt
streszczenie: "Prompt, który zamienia nieuporządkowaną wypowiedź podyktowaną na głos w precyzyjny prompt tekstowy. Najpierw sprawdza zrozumienie, wyłapuje błędy transkrypcji i zadaje pytania."
link: ""
tagi: ["dyktowanie","głos","transkrypcja","porządkowanie","meta-prompt","od Claude"]
dodano: 2026-11-30
---
## Pisać czy mówić?

- **Mówienie na głos** jest łatwiejsze i szybsze, a do tego daje więcej kontekstu: kto lubi się rozgadać, dorzuca przy okazji drobne szczegóły.
- **Pisanie na klawiaturze** bywa bardziej precyzyjne.

Ten prompt łączy oba podejścia: mówisz swobodnie, a AI porządkuje to w precyzyjną instrukcję. Przydaje się szczególnie przy dłuższych instrukcjach, których nie chce się pisać.

## Jak używać

1. Wklej poniższy prompt.
2. Na końcu wklej albo podyktuj transkrypcję swojej wypowiedzi.

## Budowa promptu

- **Uprzedzenie o jakości wejścia:** model wie, że mogą być błędy transkrypcji, powtórzenia i dygresje.
- **„Nie wykonuj jeszcze zadania”:** zatrzymuje model przed zgadywaniem.
- **Sprawdzenie zrozumienia** (co, dla kogo, po co, jakim tonem): od razu widać, czy model dobrze odczytał intencję.
- **Lista niejasności:** wyłapuje źle przepisane nazwy, liczby i nazwiska, typowe błędy dyktowania.
- **Limit pytań (maks. 3):** tylko te, bez których nie da się zrobić zadania dobrze.
- **Czysty wynik:** gotowy prompt bez dodatkowych komentarzy, do skopiowania.

## Prompt

```
Poniżej jest moja nieuporządkowana wypowiedź, podyktowana na głos. Mogą być w niej błędy transkrypcji, powtórzenia i dygresje.

Nie wykonuj jeszcze zadania. Najpierw wykonaj te kroki:
1. Napisz w 3-5 punktach, co rozumiesz: co ma powstać, dla kogo, w jakim celu i w jakim tonie.
2. Wypisz osobno rzeczy, które mogły zostać źle przepisane albo są niejasne (np. nazwy, liczby, nazwiska).
3. Zadaj mi maksymalnie 3 pytania, bez których nie zrobisz tego dobrze (jeśli uznasz to za konieczne).
4. Jak już wszystko będzie dla ciebie jasne, przygotuj dla mnie gotowy prompt tekstowy, uporządkowany, bez żadnych dodatkowych komentarzy.

Moja wypowiedź: [wklej lub podyktuj]
```

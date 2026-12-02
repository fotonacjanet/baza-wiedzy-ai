---
tytul: "Rutyny dla asystenta AI: jak w 2027 wskoczyć z AI w biznesie dwa poziomy wyżej"
rodzaj: notatka
streszczenie: "Zamiast coraz mocniejszych promptów: oddaj AI powtarzalne zadania jako skille uruchamiane automatycznie według harmonogramu (rutyny). Porównanie zakładki Scheduled w Claude Code z własnym systemem Puls."
link: "https://akademiaautomatyzacji.com/"
tagi: ["rutyny","automatyzacja","skille","Claude Code","Scheduled","Puls","asystent AI","produktywność"]
dodano: 2026-11-30
---
## Główna myśl

Ultra mocne prompty to był trend sprzed dwóch lat. Modele są teraz na tyle dobre, że nie trzeba się gimnastykować w instrukcjach. Większą różnicę robią **rutyny**: powtarzalne zadania opakowane w skille, które AI uruchamia samo, według harmonogramu, bez Twojego nadzoru.

## Co można oddać

Każdy ma zadania powtarzane codziennie, co kilka dni, raz w tygodniu albo raz w miesiącu. Przykłady:

- cotygodniowy raport z kilku źródeł dla przełożonego,
- codzienna analiza panelu Meta Ads,
- zbieranie faktur i wysyłanie ich do księgowej,
- sprawdzanie komentarzy w firmowych social mediach.

Zasada: małe, mechaniczne rzeczy, które przeklikujesz zawsze tak samo, oddajesz AI. Sam skupiasz się na tym, czego AI nie zrobi, czyli na rzeczach, które przynoszą pieniądze albo wyniki.

## Trzy pytania, na które musi odpowiadać system rutyn

1. Co AI ma wykonać?
2. Kiedy ma to wykonać?
3. Jak ma to robić, gdy nie ma Cię przy komputerze?

## Zakładka Scheduled w Claude Code

Wybierasz termin i powtarzalność, piszesz instrukcje do zadania, możesz przypiąć konektory i skille.

**Ograniczenia (według autora zbyt duże, żeby nazwać to kompletnym systemem):**
- **Działa lokalnie.** Pliki, skille i konektory są na komputerze, więc komputer musi być włączony.
- **W chmurze nie masz wszystkiego.** Aplikacja pozwala przejść do chmury, ale wtedy brakuje własnych plików i skilli. Przykład: skill analizuje Meta Ads i zapisuje raport do pliku, a Ty chcesz go mieć rano na komputerze, nie na serwerze.
- **Limity uruchomień.**

## System Puls (autorskie rozwiązanie)

Własny system obchodzący te ograniczenia, nadal oparty na abonamencie Claude Code. Jest wbudowany w szablon środowiska asystenta AI, na którym osoby w Akademii Automatyzacji budują swoich asystentów.

- nieograniczona liczba zadań, dowolne terminy i liczba uruchomień,
- podpinanie własnych skilli, konektorów i skryptów do bardziej skomplikowanej pracy,
- **najważniejsze:** asystent działa w tej samej wersji i ma te same pliki jednocześnie na komputerze i na serwerze.

Efekt: nawet przez dwa tygodnie urlopu asystent wykona kilkadziesiąt zaplanowanych zadań i wrzuci wyniki do lokalnych plików, a Ty możesz je obejrzeć z plaży.

## Do uzupełnienia

- Jak technicznie działa Puls (synchronizacja plików komputer–serwer, uruchamianie zadań).
- Moja lista zadań do oddania AI jako rutyny.

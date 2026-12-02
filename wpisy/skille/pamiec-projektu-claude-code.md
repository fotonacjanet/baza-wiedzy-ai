---
tytul: "Pamięć projektu w Claude Code: trzy warstwy, które aktualizują się same"
rodzaj: notatka
streszczenie: "Dobre praktyki budowania pamięci w projekcie Claude Code: CLAUDE.md aktualizowany automatycznie po każdym etapie, baza rozwiązanych błędów podawana agentowi wycinkami i słownik pojęć projektu."
link: ""
tagi: ["Claude Code","CLAUDE.md","pamięć","skille","kontekst","dobre praktyki","/init"]
dodano: 2026-11-30
---
## Problem

Najważniejszy plik pamięci w Claude Code to CLAUDE.md, tworzony komendą `/init`. Większość osób odpala ją raz albo od czasu do czasu, bez stałego rytmu. Agent ma wtedy nieaktualne informacje i popełnia błędy.

## Najprostsze rozwiązanie

Automatycznie odpalaj `/init`, żeby poprawiał CLAUDE.md. Sama komenda dobrze dba o jakość pliku, nie trzeba dokładać reguł.

**Kiedy:** za każdym razem, gdy dokładasz większą cegiełkę, czyli nową funkcję albo koniec etapu.

**Jak:** skill, który sprząta po fazie: sprawdza zmiany, robi commit i push na GitHuba, a przy okazji aktualizuje CLAUDE.md. Odpalasz go ręcznie albo wplatasz w większy proces (np. dynamic workflows).

## Trzy warstwy pamięci (żadnej nie aktualizuje się ręcznie)

### 1️⃣ CLAUDE.md, czyli mapa projektu

Po każdym etapie skill `/dev-pr`:
- wypycha zmiany na GitHuba i prowadzi pull requesta do merge'a,
- uzgadnia CLAUDE.md z kodem: bierze tylko decyzje z tego zadania (zapisane przy zamykaniu etapu), wpisuje je i sprawdza, czy nic nie przeczy temu, co faktycznie jest w kodzie,
- ma **limit przyrostu na jedno zadanie**, żeby CLAUDE.md nie spuchł do 40 stron, których agent i tak nie doczyta.

### 2️⃣ Baza wiedzy: „tu się już raz wywaliliśmy”

- Każdy rozwiązany problem ląduje jako notatka w `docs/solutions/` (komenda `/dev-compound`).
- W notatce: przede wszystkim **jedna reguła na przyszłość** i ścieżki plików, których dotyczy.
- Skrypt składa z notatek indeks.
- Agent budujący nową funkcję nie czyta całej bazy, tylko **wycinek z regułami pasującymi do plików, które rusza**. Robi coś przy płatnościach? Dostaje lekcje z płatności, logowania nie widzi.
- Efekt: mało tokenów, a te same błędy przestają wracać.

### 3️⃣ Słownik pojęć projektu

**Przykład z aplikacji do turniejów padla:** pole „cena turnieju” to koszt całego turnieju, a nie kwota od gracza. Agent potraktował ją jak kwotę od osoby. Testy przeszły na zielono, a na telefonie ten sam ekran pokazywał naraz „5 zł za osobę” i „40 zł od gracza”. Organizator widział, że ma zebrać 1280 zł zamiast 160.

Rozwiązanie: plik `docs/CONCEPTS.md` w każdym projekcie. To lista słów, które w tym projekcie znaczą coś konkretnego, każde w 1-2 zdaniach:

```
Cena turnieju. Koszt całego turnieju, nie kwota od osoby.
```

Agent czyta listę, zanim zacznie planować. Nowe hasła dopisuje `/dev-compound`, gdy w trakcie pracy coś ustalicie.

## Cały obieg

🔨 buduję → zamykam etap → `/dev-pr` aktualizuje CLAUDE.md → `/dev-compound` zapisuje wnioski i nowe pojęcia → kolejny etap startuje już z tą wiedzą.

Całość uruchamia jedna komenda, reszta dzieje się automatycznie.

## Jak zacząć

1. Jeden skill na koniec etapu: commit, push, poprawka CLAUDE.md.
2. Po tygodniu dorzuć notatki z rozwiązanych błędów.
3. Potem słownik pojęć.

## Do uzupełnienia

Treść skilli `/dev-pr` i `/dev-compound` (prompty lub pliki SKILL.md).

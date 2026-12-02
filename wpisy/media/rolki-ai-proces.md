---
tytul: "Rolki i animacje z AI bez modeli wideo"
rodzaj: notatka
streszczenie: "Sposób na rolki i animacje 3D, w którym obraz powstaje z kodu (three.js, Blender), a scenariuszem, głosem, renderem i montażem steruje Claude Code. Taniej i stabilniej niż modele do generowania wideo."
link: ""
tagi: ["rolki","wideo","animacja 3D","Claude Code","three.js","Blender","ElevenLabs","RunPod"]
dodano: 2026-11-30
---
Rolki i animacje 3D nie muszą powstawać w modelach do generowania wideo. Te są drogie i trudno w nich uzyskać dobry efekt dla materiału dłuższego niż ok. 20 sekund. Zamiast tego cały obraz powstaje z kodu, a wszystkim steruje Claude Code.

Prompty krok po kroku: wpis „Rolki z AI: 10 promptów od pustego folderu do gotowej rolki”. Linki i koszty: „Rolki z AI: polecane zasoby i koszty”.

## Z czego składa się system

**📝 Scenariusz (Claude Code).** Opisujesz, o czym ma być rolka i dla kogo, a Claude Code rozpisuje sceny i dialogi. Kluczowy jest plik o marce: czym zajmuje się firma, logo, kolory. Dzięki niemu rolki są spójne z marką.

**⚙️ Silnik (three.js i Blender).** Sceny, postacie, animacje, światło, przejścia i ruch powstają bezpośrednio w nich. Oba są darmowe i nie musisz umieć ich obsługiwać, bo steruje nimi skrypt zbudowany przez Claude Code.

**📎 Materiał referencyjny.** Jeśli w rolce ma być aplikacja, nagranie z Tobą albo grafiki, nie każ AI tego wymyślać. Wrzuć materiały do folderu projektu. Claude Code obejrzy wideo, wytnie klatki, wejdzie na stronę i zrobi zrzuty ekranu.

**🔊 Dźwięk (ElevenLabs).** Efekty dźwiękowe, dialogi, lektor, voiceover. Możesz sklonować swój głos i używać go w rolkach.

**🔍 Kontrola i klatki kluczowe.** Nie renderuj od razu całego filmu, bo to trwa, a w chmurze kosztuje. Niech Claude Code zrobi po jednej klatce z każdego ujęcia (za darmo, na Twoim komputerze), sam je obejrzy i poprawi oczywiste błędy, a potem oglądasz je Ty. Całość puszczasz dopiero, gdy klatki są OK.
Do tego skrypt kontrolny, który sprawdza powtarzalne rzeczy, np. czy napisy mieszczą się w kadrze albo czy coś się nie nakłada. Nowy błąd dopisujesz do skryptu i przy następnej rolce sprawdzi się sam.

**☁️ Render (opcjonalnie RunPod).** Film możesz policzyć na swoim komputerze, ale to tysiące klatek i wiele godzin. Szybciej jest wynająć karty graficzne w chmurze. Claude Code sam wynajmie kilka kart, podzieli między nie klatki i po wszystkim je usunie. RTX 4090 kosztuje 0,89 $ za godzinę.
- Rolka niecałe 2 minuty w 4K: 67 minut na 8 kartach, 7,60 $.
- Rolka 98 sekund w 1080p: 34 minuty na 8 kartach, 3,82 $.

**🎬 Montaż.** Bez osobnego programu. Claude Code składa sceny, materiały referencyjne, napisy, głos i efekty. Napisy powstają z tego, co mówi lektor, więc są zgrane co do słowa. Drugą wersję (np. z inną planszą na końcu) robi, podmieniając samą końcówkę, bez renderowania całości.

## Kroki

Zacznij od rolki na 10 sekund. Rodzaj wybierasz sam: pokaz aplikacji, ranking narzędzi, wyjaśnienie tematu, promocja albo krótka historia. Kroki są te same. Na pierwszy raz daj sobie ok. 60 minut.

1. **Narzędzia.** Zainstaluj Claude Code, załóż konto w ElevenLabs i pusty folder. Resztę Claude Code doinstaluje sam (prompt 1).
2. **Materiały i marka.** Wrzuć do folderu logo, kolory, zrzuty i nagrania. Claude Code zada kilka pytań i zrobi plik o marce (prompt 2).
3. **Scenariusz.** 10 sekund to ok. 25 słów, czyli jedna myśl. Poproś o 3 wersje i wybierz jedną (prompt 3).
4. **Głos.** Lektor z ElevenLabs i zapis, w której sekundzie pada każde słowo. Pod ten zapis podpina się ruch, napisy i dźwięki (prompt 4).
5. **Scena i klatki.** Scena w three.js, od razu w przeglądarce. Dostajesz kilka klatek z każdego ujęcia, wypisujesz uwagi, najwyżej dwie rundy poprawek (prompty 5 i 6).
6. **Gotowa rolka.** Render na Twoim komputerze, napisy, dźwięk, plik MP4 (prompt 7).
7. **Lepsza jakość.** Ta sama scena w Blenderze, a dla 4K wynajem kart na RunPod (prompty 8 i 9).
8. **Skill.** Claude Code zamienia proces w skill i następną rolkę zaczynasz jednym zdaniem (prompt 10).

Jeśli dopiero zaczynasz z takimi narzędziami, autor poleca kursy i poradniki w Akademii Automatyzacji: https://akademiaautomatyzacji.com/

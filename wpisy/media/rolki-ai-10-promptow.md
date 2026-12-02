---
tytul: "Rolki z AI: 10 promptów od pustego folderu do gotowej rolki"
rodzaj: prompt
streszczenie: "Gotowa sekwencja 10 promptów do Claude Code: narzędzia, plik o marce, scenariusz, głos, klatki, kontrola, render, Blender, chmura i skill „nowa rolka”. Plus prompty ratunkowe, gdy coś nie działa."
link: ""
tagi: ["rolki","wideo","Claude Code","three.js","Blender","ElevenLabs","RunPod","skill","od Claude"]
dodano: 2026-11-30
---
Dodatek do wpisu „Rolki i animacje z AI bez modeli wideo”. 10 promptów po kolei, od pustego folderu do gotowej rolki.

## Jak z tego korzystać

1. Załóż pusty folder i otwórz w nim Claude Code.
2. Wklejaj prompty po kolei, w jednej rozmowie. To, co w [nawiasach], podmień na swoje.
3. Po każdym prompcie obejrzyj wynik i dopiero wtedy idź dalej.

Na pierwszy raz zrób rolkę na 10 sekund z jedną myślą. Rodzaj wybierasz sam: pokaz aplikacji, ranking narzędzi, wyjaśnienie tematu, promocja, krótka historia. Prompty są te same.

## Co przygotować

- Claude Code (płatny abonament)
- Konto w ElevenLabs i klucz API: https://elevenlabs.io/pricing. Na darmowym planie nie ma licencji komercyjnej, a klonowanie głosu zaczyna się od planu Starter (stan na 25.11.2026).
- Logo, kolory, zrzuty ekranu i nagrania, które mają być widoczne w rolce
- Blender, darmowy, potrzebny dopiero od promptu nr 8: https://www.blender.org/download/
- Konto RunPod, tylko jeśli chcesz liczyć film w chmurze: https://www.runpod.io

## Budowa tych promptów

Warto podpatrzeć kilka powtarzających się zasad:
- **Jeden krok na prompt i akceptacja po każdym.** Claude Code nie idzie dalej, zanim nie zobaczysz wyniku („Niczego jeszcze nie buduj”, „Z renderem czekaj na moje ok”).
- **Pliki jako pamięć:** MARKA.md (styl), timing.json (zegar filmu), WNIOSKI.md (błędy do unikania).
- **„Gotowe” zdefiniowane liczbami:** freezedetect, rozdzielczość, długość, głośność -14 LUFS.
- **Najpierw tanio, potem drogo:** klatki zamiast filmu, test na 10 klatkach, limit kosztu w chmurze.

## Prompty

### Prompt 1. Narzędzia

```
Chcę tworzyć krótkie animowane rolki 9:16, w których cały obraz powstaje z kodu: three.js do ruchu i podglądu, później Blender do lepszej jakości, ffmpeg do montażu, ElevenLabs do głosów.

Sprawdź, co z tego mam na komputerze (Node.js, Python 3, ffmpeg, przeglądarka bez okna). Czego brakuje, zainstaluj. Jeśli potrzebujesz mojej zgody, hasła albo klucza, powiedz mi po kolei, co mam kliknąć. Klucze trzymaj w pliku .env i nigdy ich nie wypisuj.

Na koniec zrób test: narysuj w three.js obracający się sześcian, zapisz z niego 30 klatek i złóż je w plik MP4 1080×1920. Pokaż mi go i wypisz, co działa, a co nie.
```

### Prompt 2. Plik o marce

```
Obejrzyj wszystko, co jest w folderze materialy/ (logo, zrzuty, grafiki, nagrania). Potem zadawaj mi pytania, po jednym, żeby uzupełnić to, czego tam nie widać: czym zajmuje się firma, do kogo mówię, jakim tonem, jakie mam kolory i czcionki, czego nie chcę widzieć w rolkach.

Zapisz wynik w pliku MARKA.md (najwyżej jedna strona, kolory jako kody HEX) i pokaż mi go do akceptacji. Każda kolejna rolka ma się trzymać tego pliku.
```

### Prompt 3. Scenariusz

```
Na podstawie MARKA.md napisz scenariusz rolki. Rodzaj: [pokaz aplikacji / ranking narzędzi / wyjaśnienie tematu / promocja / krótka historia]. Temat: [TEMAT]. Widz ma zapamiętać jedną rzecz: [JAKĄ].

Zasady: 10 sekund, razem do 25 słów, najwyżej 3 ujęcia. Pierwsze 2 sekundy mają zatrzymać przewijanie. Tekst brzmi tak, jak ludzie mówią na co dzień, bez haseł reklamowych.

Daj mi 3 różne wersje. Każda jako lista: sekunda, co słychać, co widać na ekranie. Niczego jeszcze nie buduj, najpierw wybiorę wersję.
```

### Prompt 4. Głos i oś czasu

```
Wygeneruj w ElevenLabs głos do wybranego scenariusza. Zanim zrobisz całość, daj mi 2-3 głosy do wyboru na jednym zdaniu. Każde zdanie to osobny plik. Nazwy angielskie zapisz w tekście dla lektora tak, jak mają zabrzmieć, a w napisach zostaw oryginał.

Z nagrań zrób plik timing.json: start i koniec każdego zdania oraz czas każdego słowa. Ten plik jest zegarem całego filmu. Ruch na ekranie, cięcia, napisy i efekty dźwiękowe biorą czasy tylko z niego, niczego nie ustawiaj ręcznie.

Na koniec zrób transkrypcję nagrań, porównaj ją ze scenariuszem i wypisz różnice.
```

### Prompt 5. Scena i pierwsze klatki

```
Zbuduj rolkę w three.js jako jeden plik film.html: 1080×1920, 30 kl./s, długość z timing.json.

Co ma być na ekranie: [np. telefon z aplikacją, wykres, produkt, karty z rankingiem]. Kolory i czcionki tylko z MARKA.md.

- Każda klatka zależy tylko od swojego numeru, bez losowości i bez zegara. Zrób funkcję renderAt(sekunda), żeby dało się narysować dowolną klatkę osobno.
- Najwyżej 3 ujęcia. Energię dają cięcia, nie zoomy. Najważniejszy element zajmuje co najmniej 1/4 szerokości kadru.
- Ekrany, logo i grafiki bierz tylko z folderu materialy/. Jeśli czegoś brakuje, zapytaj, nie wymyślaj.
- Bez poświat, fioletowych gradientów i napisów, o które nie prosiłem.

Nie renderuj filmu. Zrób po jednej klatce z początku, środka i końca każdego ujęcia, ułóż je na jednym obrazku z podpisami i pokaż mi go. Daj mi też link do podglądu w przeglądarce.
```

### Prompt 6. Kontrola klatek

```
Moje uwagi do klatek: [UWAGI].

Zanim je poprawisz, obejrzyj klatki jak reżyser, który szuka błędów, i dopisz swoje: czy coś wisi w powietrzu, czy elementy się nie nakładają, czy kadr niczego nie ucina, czy napisy mieszczą się w kadrze i da się je przeczytać na telefonie, czy w tekstach nie ma literówek, czy kolory i logo zgadzają się z MARKA.md.

Popraw wszystko i pokaż klatki jeszcze raz. Najwyżej dwie rundy, potem pytasz mnie.

Do tego napisz skrypt kontrola.py, który sprawdza liczbami to, co da się zmierzyć, i załóż plik WNIOSKI.md. Każdy błąd zapisuj tam jednym zdaniem i czytaj ten plik przed każdą następną rolką.
```

### Prompt 7. Render i montaż

```
Klatki zaakceptowane. Policz najpierw czas na 10 klatkach i powiedz mi, ile zajmie całość.

Potem wyrenderuj film klatka po klatce przez przeglądarkę bez okna (nie nagrywaj ekranu) i złóż go w ffmpeg: obraz, głos, efekty dźwiękowe i napisy z timing.json, po 2-3 słowa naraz, czytelne na telefonie. Głośność -14 LUFS, plik MP4 w H.264.

Gotowe znaczy, że sprawdziłeś to wszystko i podałeś mi wynik liczbą:
- freezedetect w ffmpeg: zero zamrożonych fragmentów, których nie planowaliśmy,
- napisy zgadzają się z głosem,
- rozdzielczość 1080×1920, długość jak w timing.json, jest ścieżka dźwiękowa.
Nieudany render albo brak czcionki to zwykła przeszkoda: napraw i idź dalej. Zatrzymaj się tylko wtedy, gdy brakuje czegoś, co mogę dać wyłącznie ja.
```

### Prompt 8. Lepszy wygląd w Blenderze

```
Przenieś tę samą scenę do Blendera. Steruj nim tylko skryptami w Pythonie (blender -b), bez klikania. Treść, czasy i ruch zostają bez zmian, zmienia się wygląd:

- Skala: wszystko w metrach, w prawdziwych rozmiarach.
- Kamera: blisko najważniejszego elementu, z głębią ostrości ustawioną na niego, f/2.8 do f/5.6 w zbliżeniach. Bez trzęsienia.
- Światło: jedno główne źródło, które widać w scenie (okno, lampa, ekran). Najważniejszy element na tle ciemniejszym od siebie.
- Materiały: zaokrąglone wszystkie krawędzie, powierzchnie ze skanów z Poly Haven zamiast jednolitych kolorów.
- Wykończenie po renderze: lekka poświata na jasnych miejscach, winieta, drobne ziarno.

Nie renderuj filmu. Zrób po jednej klatce z każdego ujęcia i pokaż je obok klatek z three.js. Podaj czas jednej klatki i szacunek całości w EEVEE i w Cycles. Z renderem czekaj na moje „ok”.
```

### Prompt 9. Render w chmurze (opcjonalnie)

```
Chcę wyrenderować ten film w [4K / 1080p] na RunPod przez API. Klucz jest w .env (RUNPOD_API_KEY), nie wypisuj go. Limit całości: [5] $.

Zanim cokolwiek wynajmiesz:
1. Policz, które klatki wymagają renderu 3D, a które to płaskie ekrany do policzenia na moim komputerze.
2. Zrób test: 10 klatek na 2 kartach. Podaj czas klatki i szacunek czasu i kosztu całości.
3. Czekaj na moje „tak”.

Każda karta liczy co N-tą klatkę, żeby padnięta maszyna zabrała tylko swój kawałek. Gotowe klatki ściągaj w trakcie. Nie przekraczaj limitu, a jeśli szacunek go przekracza, zatrzymaj się i zapytaj.

Po renderze usuń wszystkie maszyny, sprawdź w API, że nie działa żadna, i pokaż mi wynik razem z saldem przed i po.
```

### Prompt 10. Skill na kolejne rolki

```
Zrób z tego, co zbudowaliśmy, skill „nowa rolka”. Następną rolkę chcę zacząć jednym zdaniem: „nowa rolka: [temat]”.

Skill czyta MARKA.md i WNIOSKI.md, używa tych samych skryptów i zatrzymuje się na moją akceptację w trzech miejscach: po scenariuszu, po klatkach i przed renderem, który coś kosztuje. Po każdej rolce dopisuje nowe wnioski. Na koniec przetestuj go na krótkim temacie i pokaż mi, co się zmieniło.
```

## Gdy coś nie działa, wklej to

**Najważniejszy element jest za mały**

```
Najważniejszy element ma zajmować co najmniej 1/4 szerokości kadru w każdym głównym ujęciu. Zmierz to na klatkach i podaj liczby.
```

**Film stoi w miejscu, a Claude Code mówi, że gotowe**

```
Uruchom freezedetect i policz zmianę między klatkami w każdej sekundzie. Popraw każdy zamrożony fragment, którego nie zamawiałem.
```

**Dźwięk się rozjeżdża**

```
Każdy efekt bierze czas z timing.json. Nic nie jest ustawione ręcznie.
```

**Rzeczy wchodzą w siebie**

```
Zaplanuj ruch tak, żeby te obiekty nie mogły się spotkać. Osobne tory, nie poprawki po fakcie.
```

**Pojawiły się napisy, o które nie prosiłem**

```
Na ekranie są tylko te teksty: [lista]. Nic więcej.
```

**Kolor marki zmienia się pod światłem**

```
Przyciemnij światło przy tym elemencie, koloru nie zmieniaj.
```

**Przerwał w połowie**

```
Skończone znaczy, że plik MP4 istnieje i wszystkie kontrole przeszły. Pracuj dalej.
```

Lista na podstawie wpisu @flxrnc (w zasobach) i błędów z rolek autora.

---
tytul: "Rolki z AI: polecane zasoby i koszty"
rodzaj: zasob
streszczenie: "Wpisy, filmy, wątki z Reddita, skille i biblioteki modeli do robienia rolek z Claude Code i Blenderem, plus zestawienie realnych kosztów renderu."
link: "https://x.com/flxrnc/status/2120207374250049675"
tagi: ["rolki","wideo","Blender","three.js","Poly Haven","RunPod","koszty"]
dodano: 2026-11-30
---
Zasoby zebrane przy budowie procesu z wpisu „Rolki i animacje z AI bez modeli wideo”.

## Zacznij od tego

1. **@flxrnc, „The Fable 5.2 Motion Playbook”.** Długi wpis z promptami, ustawieniami i skryptami do filmów w three.js. Najwięcej gotowych rzeczy do skopiowania. https://x.com/flxrnc/status/2120207374250049675
2. **Riley Brown, kulisy filmu „The Fable of Clawd”.** Cały proces krok po kroku: scenariusz, wygląd, agenci, render, błędy i poprawki. Są tam arkusze klatek, na których agent sam szuka błędów przed renderem, i to samo ujęcie przed przyciemnieniem światła i po. https://claude.ai/artifact/BkA6dzdGMx796WymCFpRyZ
3. **Riley Brown, kulisy filmu „The Edge”.** Krótsza wersja: prompt i 5 etapów pracy (ekran, plan, animacja, render, wykończenie). https://claude.ai/artifact/QGWUAjRrzRzZWGcQzSMLfa
4. **Reddit, „13 Shortsów w Blenderze, jeden ma 38 tys. wyświetleń”.** Rolki na zwykłym laptopie, bez chmury. https://www.reddit.com/r/ClaudeAI/comments/1xlk43r/i_had_claude_code_build_13_3d_youtube_shorts_in/

## Filmy, które powstały w ten sposób

- „The Edge”, wpis z filmem: https://x.com/rileybrown/status/2119902109709537708
- „The Fable of Clawd”, wpis z filmem: https://x.com/rileybrown/status/2121642720045261185
- Ten sam film w 4K: https://www.youtube.com/watch?v=Bvb4DxB35MM

## YouTube

- Riley Brown, „Claude Fable 5.2 Feels Like AGI”: rozdział o Blenderze od 0:41 do 6:24. https://www.youtube.com/watch?v=XQfbNtp67OE
- Nate Herk, „Claude Code + Blender = Insane 3D Renders”: https://www.youtube.com/watch?v=ezCmuRCAVXY
- Dan Kieft, „Claude + Blender Is The Best Way To Make AI Videos (Full Course)”: scena z Blendera jako wzór ruchu dla modelu wideo. https://www.youtube.com/watch?v=OO6J2w_FBnE
- John Renaldi, „Claude Code + Blender (rendered on runpod cloud GPUs)”: https://www.youtube.com/watch?v=ycm-dKPP5z4
- AI Dev Challenge, „Blender MCP vs Headless”: porównanie dwóch sposobów sterowania Blenderem. https://www.youtube.com/watch?v=TiYFme-3RCI

## Reddit

- Fotorealistyczne sceny w Blenderze, trzy nieudane próby i co je naprawiło: https://www.reddit.com/r/ClaudeAI/comments/1xhi21l/i_got_claude_opus_55_to_render_photoreal_blender/
- Pełny prompt na minutowy film o maskotce: https://www.reddit.com/r/ClaudeAI/comments/1xgu73u/claude_opus_55_is_insane_in_creating_creating_3d/
- Film z rozpisanymi kosztami i narzędziami: https://www.reddit.com/r/TopologyAI/comments/1xywze6/opus_55_gpt_blender/
- Dlaczego warto dzielić robotę na małe zadania: https://www.reddit.com/r/ClaudeAI/comments/1xmcwbt/opus_55_medium_with_blender_mcp_is_insane_with/

## Narzędzia i skille

- **blender-skills**, skille do Blendera dla Claude Code: https://github.com/EL4CTEO/blender-skills
- **mcp-for-blender**, Claude steruje otwartym Blenderem: https://github.com/ahujasid/mcp-for-blender
- **Oficjalny MCP Blendera:** https://www.blender.org/lab/mcp-server/
- **hyperframes**, wideo z HTML-a: https://github.com/heygen-com/hyperframes
- **three.js:** https://threejs.org

## Modele, tekstury i dźwięki

- **Poly Haven**, tekstury, niebo i modele na licencji CC0, także komercyjnie: https://polyhaven.com
- **BlenderKit**, modele i materiały do Blendera: https://www.blenderkit.com
- **Mixamo**, gotowe animacje, jeśli w rolce mają być postacie: https://www.mixamo.com

## Ile to kosztuje

| Film | Sprzęt i czas | Koszt renderu |
|---|---|---|
| Rolka autora, niecałe 2 min w 4K | 8 kart, 67 min | 7,60 $ (z próbami i podglądami 11 $) |
| Kolejna rolka, 98 s w 1080p | 8× RTX 4090, 34 min | 3,82 $ (z testem 3,97 $) |
| Riley Brown, „The Edge”, 59 s w 4K | 10 kart, 52 min | 5,75 $ |
| Riley Brown, „The Fable of Clawd”, 2:19 w 4K | 89 maszyn (najwyżej 36 naraz), ok. 4,5 h od promptu do filmu | ok. 21 $ |
| Reddit, film 1080p | 7 kart | ok. 7 $ (tokeny z abonamentu, w cenach API ok. 140 $) |
| Reddit, Shortsy na laptopie (M3 Pro, EEVEE) | 1,6–4,4 s na klatkę | 0 $ |

Do tego dochodzi abonament na Claude Code i ElevenLabs.

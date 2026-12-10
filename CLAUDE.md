# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# Legend of Majak

Prosta gra przygodowa 2D w klimacie Game Boya. Projekt do nauki: ma być banalna i grywalna, nie ambitna.

## Technika
- Jeden plik `index.html`: vanilla JS + canvas, bez bibliotek i zewnętrznych assetów.
- Grafika rysowana kodem, pixel art 16x16, skala x3.
- Paleta: #0f380f #306230 #8bac0f #9bbc0f.
- Mapa jako tablica stringów (każdy znak = typ kafelka), łatwa do ręcznej edycji.

## Gra
- Widok z góry, ruch strzałkami/WASD.
- Świat to biuro korporacyjne: open space z cubicle'ami, gabinety, sala konferencyjna, kuchnia i toalety. Przeszkodą jest wszystko poza wykładziną i drzwiami.
- Walka w czasie rzeczywistym na tej samej mapie: gracz ma kij golfowy, wrogowie idą na gracza, obie strony mają HP.
- Własna postać i świat, bez nazw i postaci z Zeldy/Pokémon.

## Zasady pracy
- Małe iteracje. Implementuj tylko to, o co proszę.
- Bez funkcji „na zapas” i bez refaktoryzacji, jeśli o nią nie poproszę.
- Edytuj tylko potrzebne fragmenty, nie przepisuj całego pliku.
- Po każdej zmianie: 1–2 zdania co zmieniłeś i jakie klawisze działają.
- Krótkie komentarze przy kluczowych sekcjach (pętla gry, kolizje, walka), bo uczę się na tym kodzie.
- Gra ma wersję mobilną (panel dotykowy udaje klawisze). Przy każdym nowym klawiszu podepnij go pod przycisk panelu, a przy każdym napisie z nazwą klawisza dodaj wersję mobilną.

## Plan
1. Mapa + chodzenie + kolizje.
2. Kij golfowy + wrogowie + obrażenia.
3. Serduszka HP, Game Over, respawn wrogów, licznik zabitych.
Dalsze rzeczy tylko na wyraźną prośbę.

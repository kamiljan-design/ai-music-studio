# Architektura v2.0

Statyczna aplikacja PWA: HTML/CSS/JavaScript, manifest, service worker i lokalne `localStorage`. Nie ma serwera ani bezpośredniego połączenia z API Suno. Przycisk otwiera oficjalną stronę tworzenia w Suno.

## Przepływ
1. Użytkownik wprowadza dane po polsku.
2. Wybrane gotowe style są mapowane na angielskie opisy.
3. Aplikacja składa prompt z pól formularza.
4. Użytkownik kopiuje prompt i wkleja go w Suno.

Automatyczne tłumaczenie dowolnego tekstu wymaga osobnego backendu i dostawcy AI; nie jest częścią tej wersji.

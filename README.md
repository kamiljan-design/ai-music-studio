# AI Music Studio — Android Edition

Prywatny, mobilny prototyp PWA do przygotowywania pomysłów, tekstów i promptów dla Suno. Interfejs jest po polsku i został zaprojektowany z myślą o telefonach.

## Co działa w wersji 1.0
- kreator opisu utworu (gatunek, wokal, nastrój, tempo, instrumenty);
- generator promptu do skopiowania;
- opcjonalne pole na własny tekst piosenki;
- lokalna biblioteka projektów w `localStorage`;
- skrót do `https://suno.com/create`;
- podstawowa obsługa PWA/offline przez service worker.

## Ważne ograniczenie integracji Suno
Ta wersja **nie łączy się bezpośrednio z API Suno**. Otwiera oficjalną stronę tworzenia Suno, a użytkownik ręcznie wkleja przygotowany prompt. Nie używa nieoficjalnych endpointów ani nie przechowuje hasła do Suno. Bez oficjalnego, autoryzowanego dostępu do API nie należy obiecywać automatycznego generowania utworów z poziomu tej aplikacji.

## Uruchomienie lokalne do testu
Samo otwarcie `index.html` w menedżerze plików pozwala przetestować kreator, ale instalacja PWA i service worker wymagają hostingu HTTPS (albo localhost).

## Publikacja przez GitHub Pages — z telefonu
1. Zaloguj się lub utwórz konto na GitHub.
2. Utwórz nowe publiczne repozytorium, np. `ai-music-studio`.
3. Rozpakuj ZIP na telefonie. Wgraj wszystkie pliki i foldery z tego projektu do głównego katalogu repozytorium (nie wgrywaj samego ZIP-a).
4. W repozytorium otwórz **Settings → Pages**.
5. W sekcji Build and deployment wybierz **Deploy from a branch**, gałąź `main` i folder `/ (root)`, następnie Save.
6. Poczekaj na publikację. GitHub pokaże adres w rodzaju `https://TWOJ_LOGIN.github.io/ai-music-studio/`.
7. Otwórz ten adres w Chrome na Androidzie.
8. W menu Chrome wybierz **Zainstaluj aplikację** lub **Dodaj do ekranu głównego**.

Nazwy pozycji menu mogą się nieznacznie różnić zależnie od wersji Chrome i Androida.

## Codzienne używanie
1. Otwórz AI Music Studio z ekranu głównego.
2. Wpisz nazwę projektu i pomysł na piosenkę.
3. Ustaw gatunek, wokal, nastrój i tempo.
4. Opcjonalnie wklej własny tekst.
5. Naciśnij **Przygotuj prompt do Suno**, a następnie **Kopiuj prompt**.
6. Naciśnij **Otwórz Suno**, zaloguj się i wklej prompt w odpowiednie pola. Własne lyrics najlepiej wkleić do pola tekstu w trybie Custom, a opis brzmienia do pola stylu.
7. Zapisz projekt w aplikacji. Pobraną piosenkę pobierz z Suno osobno na telefon.

## Prywatność i kopie
- Projekty są przechowywane lokalnie w pamięci przeglądarki (localStorage).
- Nie ma serwera aplikacji i nie wysyłamy Twoich promptów do zewnętrznego backendu.
- Wyczyść dane witryny = możesz utracić zapisane projekty. Ważne teksty kopiuj również do pliku lub notatek.
- Nie wpisuj do aplikacji haseł ani kluczy API.

## Struktura
- `index.html` — cały interfejs i logika kreatora.
- `manifest.webmanifest` — metadane PWA.
- `sw.js` — cache zasobów offline.
- `icon.svg` — ikona aplikacji.
- `docs/` — architektura i SOP.

## Testy odbiorcze
- Otwórz stronę na Androidzie i sprawdź układ mobilny.
- Wygeneruj prompt z i bez własnego tekstu.
- Skopiuj prompt i wklej go do aplikacji notatek.
- Zapisz projekt, przejdź do „Moje projekty”, wczytaj go i usuń.
- Po instalacji otwórz aplikację raz online, następnie sprawdź ponowne uruchomienie.
- Sprawdź otwarcie Suno i ręczne wklejenie promptu.

## Licencja
Prywatny starter projektowy. Sprawdź warunki Suno dotyczące praw do utworów, komercyjnego użycia i pobierania w ramach swojego planu.

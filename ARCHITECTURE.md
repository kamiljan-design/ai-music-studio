# Architektura

## Widok systemu

```mermaid
flowchart TD
  U[Użytkownik / Android Chrome] --> PWA[AI Music Studio PWA]
  PWA --> UI[Kreator promptów]
  PWA --> LIB[Biblioteka localStorage]
  UI --> CLIP[Schowek Androida]
  UI --> SUNO[Oficjalna strona Suno]
  SUNO --> USER[Użytkownik generuje utwór na koncie Suno]
  USER --> DL[Pobranie audio na telefon]
```

## Przepływ tworzenia

```mermaid
sequenceDiagram
  participant U as Użytkownik
  participant A as AI Music Studio
  participant L as localStorage
  participant S as Suno
  U->>A: Wpisuje pomysł i wybiera styl
  A->>A: Buduje prompt
  U->>A: Kopiuj prompt / Zapisz projekt
  A->>L: Zapis projektu lokalnie
  U->>S: Otwiera Suno
  U->>S: Wkleja prompt i uruchamia generowanie
  S-->>U: Gotowy utwór w koncie Suno
  U->>U: Pobiera audio na Androida
```

## Decyzje techniczne
- PWA zamiast natywnej aplikacji Android: łatwiejsze wdrożenie bez kompilatora i komputera.
- Brak backendu: minimalny koszt i brak potrzeby utrzymywania serwera.
- `localStorage`: proste lokalne przechowywanie małej biblioteki projektów tekstowych.
- Suno przez oficjalny interfejs WWW: brak założenia o dostępności publicznego API.
- Service worker: cache plików aplikacji; generowanie muzyki wymaga połączenia z internetem.

## Ograniczenia
- Brak automatycznego pobierania statusu generowania z Suno.
- Brak synchronizacji projektów między urządzeniami.
- Dane lokalne mogą zostać usunięte przez wyczyszczenie danych witryny.
- Aplikacja nie przechowuje plików audio; audio należy pobierać z Suno.

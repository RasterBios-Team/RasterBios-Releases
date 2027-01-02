# RasterBios - pierwsze uruchomienie w Windows x64

Przygotuj paczkę `RasterBios-Windows-x64.zip` i własny obraz płyty PlayStation.
Na początek możesz użyć wbudowanego trybu startu bez pliku BIOS.

Jeśli aktualizujesz program, zamknij grę i launcher. Skopiuj katalog
`%LOCALAPPDATA%\RasterBios\saves` oraz używane karty pamięci z innych folderów.
Rozpakuj nową wersję do osobnego katalogu. Zostaw poprzednią do czasu
sprawdzenia, czy gra wczytuje Twoje postępy.

## 1. Rozpakuj program

Kliknij archiwum prawym przyciskiem, wybierz **Wyodrębnij wszystkie** i otwórz
rozpakowany folder. Uruchom **RasterBios.exe**. Drugi plik, `RasterBios.Core.exe`,
zostaw w tym samym folderze. Aplikacja uruchomi go po wybraniu gry.

Jeśli widzisz tylko pliki źródłowe i `CMakeLists.txt`, masz paczkę dla programistów.
Użyj wydania Windows x64 albo wykonaj kroki z sekcji „Kompilacja w Windows”
w pliku README.md dołączonym do źródeł.

## 2. Wybierz grę

- **Jedna gra** - w zakładce **Biblioteka** kliknij **Otwórz plik** i wskaż obraz płyty.
- **Kolekcja gier** - kliknij **Wybierz folder**, wskaż katalog z grami,
  zaznacz tytuł na liście i kliknij **Uruchom grę**.

Obsługiwane formaty to CUE, BIN, IMG, ISO, PBP i CHD. Jeśli gra ma plik CUE
i kilka plików BIN, wybierz CUE i zachowaj nazwy oraz układ katalogów wszystkich
ścieżek. Otwarcie samego pliku BIN ze ścieżką danych może pozbawić grę
muzyki CD-DA. W grze wielopłytowej zacznij od pierwszej płyty. Gdy gra poprosi
o zmianę, naciśnij **F6** i wskaż obraz następnej płyty.

## 3. Sprawdź sterowanie

Możesz od razu użyć klawiatury. Jeśli wolisz pad, podłącz go przed uruchomieniem
gry. W zakładce **Kontroler** sprawdź reakcję przycisków i ustaw martwą strefę
lewego drążka. W grze drążek zastępuje przyciski kierunkowe.

| Funkcja | Klawiatura gracza 1 |
|---|---|
| Start / Select | Enter / Backspace |
| Kierunki | Strzałki |
| Krzyżyk / kółko | Z / X |
| Kwadrat / trójkąt | A / S |
| L1 / R1 | Q / W |
| L2 / R2 | 1 / 2 |
| Pauza emulatora / wznowienie | Spacja |
| Pełny ekran / okno | F11 |
| Zmiana siły filtra CRT | F10 |
| Zrzut ekranu PNG | F12 |
| Przyspieszenie bez dźwięku | Przytrzymaj Tab |
| Wybór slotu zapisu | Ctrl + cyfra od 1 do 5 |
| Zapis / wczytanie stanu | F5 / F9 |
| Zmiana płyty na prośbę gry | F6 |
| Zamknięcie gry | Esc |

Przed wyjściem zapisz postęp. [Jak korzystać z karty pamięci i szybkich zapisów](INSTRUKCJA_ZAPISOW.md).

## 4. Dopasuj obraz i dźwięk

Na pierwszą próbę zostaw ustawienia domyślne. Zmiany w **Ustawieniach**
zastosują się przy kolejnym uruchomieniu gry.

- **Karta graficzna** - pozostaw **Automatycznie** lub wybierz kartę z listy.
  Ustawienie działa w trybie **CPU + GPU**.
- **Grafika HD** - na zgodnej karcie z obsługą Direct3D 11 wybierz **CPU + GPU**
  i **Bezpośrednio na GPU**. Ustaw **Rozdzielczość renderowania** na 720p,
  a jeśli gra działa płynnie, wypróbuj 1080p.
- **Porównuj PS1 i HD przy starcie** - w trybie HD zaznacz tę opcję, aby
  widzieć po lewej natywny obraz PS1, a po prawej tę samą scenę w HD.
  **F7** przełącza porównanie, **F8** ukrywa lub pokazuje linię i podpisy.
  Klawisze **[** i **]** przesuwają granicę co 5 punktów procentowych.
  Skróty działają tylko w bieżącej sesji. Ustawienie startowe zmienisz w launcherze.
- **Pełny ekran** - zaznacz tę opcję lub użyj **F11** w grze. Rozdzielczość
  wyjściowa określa rozmiar okna. Czarne pasy po bokach zachowują proporcje 4:3.
- **Dźwięk** - jeśli słyszysz krótkie przerwy, wypróbuj **Stabilne audio**.
  Większy zapas dźwięku może nieznacznie zwiększyć opóźnienie.

## 5. Menu Gra

- **CRT** przyciemnia linie obrazu. Wybierz poziom subtelny, średni lub mocny.
  **F10** zmienia poziom tylko na czas sesji. Poniżej 480 pikseli wysokości obrazu
  filtr pozostaje wyłączony. W widoku porównawczym działa po obu stronach.
- **Pro HUD** włącza licznik FPS, pokazuje aktywny raster CPU lub GPU,
  oznaczenie HD i pasek zapełnienia kolejki dźwięku. XA lub CD-DA oznacza
  ostatnią aktywność odczytu dźwięku z płyty. W pozostałych chwilach widać SPU.
  Kilka źródeł może grać jednocześnie.
- **F12** zapisuje obraz okna gry z filtrem i licznikiem w PNG.
  Otwórz **Gra > Folder zrzutów ekranu**. Zapis może na moment zatrzymać obraz.
- Przytrzymaj **Tab**, żeby przyspieszyć grę bez dźwięku. Po puszczeniu
  klawisza wróci zwykłe tempo. Szybkość zależy od komputera i gry.
- **Zamień strzałki z WASD** przenosi kierunki na WASD, a wcześniejsze
  funkcje tych liter na odpowiednie strzałki. Osobno możesz zamienić Z z X.

### Profil wybranej gry

Wybierz tytuł w bibliotece, ustaw obraz, dźwięk i klawisze, a następnie wybierz
**Gra > Zapisz ustawienia dla wybranej gry**. Launcher zastosuje tę kopię przy
każdym starcie płyty o tym samym identyfikatorze. Menu nadal pokazuje ustawienia
globalne. Aby zmienić profil, zapisz go ponownie. **Przywróć ustawienia globalne
dla gry** usuwa tylko profil ustawień. Wspólną kartę przypisuj nadal w zapisach gry.
Zmiana profilu nie usuwa karty ani stanów. BIOS pozostaje ustawieniem globalnym.

### Powtórki z klawiatury

1. W bibliotece wybierz płytę i **Gra > Nagraj grę z klawiatury**.
2. Gra wystartuje w trybie hybrydowym bez wcześniejszych zapisów. Użyj klawiatury
   i zakończ grę klawiszem **Esc**. Nagranie bez sterowania nie utworzy pliku.
3. Znajdziesz plik `.rbreplay` w **Gra > Folder powtórek**. Do odtworzenia wybierz
   tę samą płytę, **Gra > Odtwórz powtórkę** i zapisany plik.

Plik zawiera identyfikator gry, cykl zakończenia i zdarzenia klawiatury.
Potrzebujesz własnego obrazu płyty i tej samej wersji rdzenia. Inne wydanie gry
lub zmiana taktowania emulacji może zmienić przebieg. W tych sesjach pad, trwała
karta, zmiana płyty i szybkie zapisy są wyłączone. **Esc** kończy odtwarzanie.

### Komunikaty w trakcie gry

Gdy urządzenie graficzne przestanie odpowiadać, emulator spróbuje przejść na CPU.
Po trzech kolejnych niepełnych porcjach dźwięku może zasugerować w tytule okna
włączenie **Stabilnego audio**. Opcję możesz włączyć przed kolejnym uruchomieniem.

## Gdy gra się nie uruchamia

| Objaw | Co sprawdzić |
|---|---|
| Brakuje pliku RasterBios.Core.exe | Rozpakuj ponownie całe wydanie Windows do jednego folderu. |
| Biblioteka jest pusta | Kliknij **Odśwież** lub wskaż obraz bezpośrednio przez **Otwórz plik**. |
| Nie można otworzyć CUE | Sprawdź, czy pliki BIN wskazane w CUE są obok niego lub w jego podfolderach. |
| Brakuje muzyki, filmów lub dialogów | Sprawdź kompletność obrazu płyty. Jeśli masz kilka plików BIN, otwórz plik CUE. |
| Szybki zapis jest niedostępny | Wybierz właściwą płytę i slot. Upewnij się, że oba pliki EXE pochodzą z tego samego wydania. |
| Czarny ekran albo niedostępne HD | Wybierz rasteryzację **CPU** z prezentacją **SDL** i uruchom grę ponownie. |

Jeśli problem wraca, w **Ustawieniach** kliknij **Otwórz ostatni log**.
Zanotuj wersję RasterBios, tytuł i region gry, numer płyty, format obrazu,
tryb grafiki i ostatni komunikat błędu. Przed udostępnieniem logu usuń prywatne ścieżki.

# RasterBios 0.2.0

Emulator PlayStation 1 dla Windows x64. Projekt i realizacja **Proxo** przy współpracy z **Eggy**.

**[Pobierz RasterBios dla Windows x64](https://github.com/RasterBios-Team/RasterBios-Releases/releases/latest/download/RasterBios-Windows-x64.zip)** · [Wszystkie wydania i aktualizacje](https://github.com/RasterBios-Team/RasterBios-Releases/releases)

## Co nowego w v0.2.0

- **Gry i obrazy płyt.** Poprawiliśmy wykrywanie sektorów w obrazach CHD i ISO,
  obsługę ścieżek CUE i odczyt pozycji napędu. W Gran Turismo 2 można już
  rozpocząć próbę B-1, która wcześniej kończyła się czarnym ekranem.
- **Dźwięk.** RasterBios odtwarza muzykę CD-DA z wielościeżkowych obrazów CUE/BIN.
  Poprawiliśmy pogłos i modulację dźwięku. Przy wczytywaniu zapisu z pliku
  i przez F9 emulator zachowuje ten sam rytm próbkowania.
- **Obraz.** Poprawiliśmy rysowanie krawędzi i utrzymanie szczegółów HD
  przy przejściach między scenami w Silent Hill. Obsługa zapytań GP1(10h-1Fh)
  przywraca obraz w Ping Pong PS1. Szybkie zapisy RBST v19 zachowują
  niezerową odpowiedź GPU.
- **Diagnostyka.** W 240p Test Suite PS1 sprawdziliśmy start obu wariantów
  i wybór Drop Shadow Test w menu wersji EMU. Obrazy testowe pobiera się osobno.

[Sprawdzone gry](#sprawdzone-gry)

## Pierwsze uruchomienie

1. Rozpakuj cały plik **RasterBios-Windows-x64.zip** do jednego folderu.
2. Uruchom **RasterBios.exe**. Zostaw plik RasterBios.Core.exe w tym samym folderze.
3. W zakładce **Biblioteka** kliknij **Otwórz plik** i wybierz własny obraz gry. Jeśli masz pliki CUE i BIN, wskaż CUE.

Gry i BIOS Sony nie są dołączone. Na początek możesz użyć wbudowanego trybu startu HLE.
Jeśli system zgłosi brak MSVCP140 lub VCRUNTIME140, zainstaluj [Microsoft Visual C++ Redistributable x64](https://aka.ms/vc14/vc_redist.x64.exe).

[Instrukcja uruchomienia i sterowania](INSTRUKCJA_URUCHOMIENIA.md) · [Zapisy i zmiana płyt](INSTRUKCJA_ZAPISOW.md)

## Aktualizacja programu

Zamknij grę i launcher. Skopiuj folder `%LOCALAPPDATA%\RasterBios\saves`
oraz karty pamięci przechowywane poza nim. Rozpakuj nowe wydanie do osobnego
folderu. Używaj obu plików EXE z tego samego archiwum. Przed powrotem do
starszej wersji zapisz postęp w menu gry na karcie pamięci. Starsze wydania
mogą nie otworzyć nowych szybkich zapisów RBST v19.

## Sprawdzone gry

Sprawdziliśmy wybrane fragmenty rozgrywki w 11 grach.

- Alien Trilogy
- Alone in the Dark: The New Nightmare
- Castlevania: Symphony of the Night
- Crash Bash
- Crash Team Racing
- Gran Turismo
- Gran Turismo 2
- Silent Hill
- Spider-Man
- Spyro the Dragon
- Tekken 3

## Informacje o projekcie

[Jak działa RasterBios](ARCHITECTURE.md) · [Warunki korzystania](LICENSE) · [Biblioteki zewnętrzne](THIRD_PARTY_NOTICES.md)

© 2026 Proxo. Wszelkie prawa zastrzeżone.

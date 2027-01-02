# RasterBios 0.3.0

Emulator PlayStation 1 dla Windows x64. Projekt i realizacja **Proxo** przy współpracy z **Eggy**.

**[Pobierz RasterBios dla Windows x64](https://github.com/RasterBios-Team/RasterBios-Releases/releases/latest/download/RasterBios-Windows-x64.zip)** · [Wszystkie wydania i aktualizacje](https://github.com/RasterBios-Team/RasterBios-Releases/releases)

## Pierwsze uruchomienie

1. Rozpakuj cały plik **RasterBios-Windows-x64.zip** do jednego folderu.
2. Uruchom **RasterBios.exe**. Zostaw plik RasterBios.Core.exe w tym samym folderze.
3. W zakładce **Biblioteka** kliknij **Otwórz plik** i wybierz własny obraz gry. Jeśli masz pliki CUE i BIN, wskaż CUE.

Gry i BIOS Sony nie są dołączone. Na początek możesz użyć wbudowanego trybu startu HLE.
Jeśli system zgłosi brak MSVCP140 lub VCRUNTIME140, zainstaluj [Microsoft Visual C++ Redistributable x64](https://aka.ms/vc14/vc_redist.x64.exe).

[Instrukcja uruchomienia i sterowania](INSTRUKCJA_URUCHOMIENIA.md) · [Zapisy i zmiana płyt](INSTRUKCJA_ZAPISOW.md)

## Nowości w wersji 0.3.0

- Wybierz kartę graficzną w ustawieniach lub pozostaw wybór automatyczny.
- Naciśnij **F7**, aby porównać obraz PS1 i HD. Klawisze **[** i **]** przesuwają granicę, a **F8** ukrywa lub pokazuje oznaczenia.
- Użyj **F10** do zmiany filtra CRT, **F12** do zapisania zrzutu PNG i **Tab** do chwilowego przyspieszenia gry bez dźwięku.
- W menu **Gra** znajdziesz profile ustawień, Pro HUD i powtórki z klawiatury.
- Szybkie zapisy obsługują formaty RBST od v1 do v22.

Na zintegrowanej karcie graficznej zacznij od 720p. Jeśli gra zwalnia,
wyłącz porównanie PS1 i HD lub wybierz niższą rozdzielczość renderowania.

## Aktualizacja programu

Zamknij grę i launcher. Skopiuj folder `%LOCALAPPDATA%\RasterBios\saves`
oraz karty pamięci przechowywane poza nim. Rozpakuj nowe wydanie do osobnego
folderu. Używaj obu plików EXE z tego samego archiwum. Przed powrotem do
starszej wersji zapisz postęp w menu gry na karcie pamięci. Starsze wydania
mogą nie otworzyć nowych szybkich zapisów RBST v20-v22.

## Sprawdzone gry

RasterBios przetestowaliśmy w 18 grach.

- Alien Trilogy
- Alone in the Dark: The New Nightmare
- Castlevania: Symphony of the Night
- Crash Bash
- Crash Team Racing
- DOOM
- Gran Turismo
- Gran Turismo 2
- Harry Potter and the Chamber of Secrets
- Metal Gear Solid
- Nightmare Creatures
- Nightmare Creatures II
- Ping Pong PS1
- Rayman 2: The Great Escape
- Silent Hill
- Spider-Man
- Spyro the Dragon
- Tekken 3

## Sprawdzone programy diagnostyczne

- 240p Test Suite PS1

## Informacje o projekcie

[Jak działa RasterBios](ARCHITECTURE.md) · [Warunki korzystania](LICENSE) · [Biblioteki zewnętrzne](THIRD_PARTY_NOTICES.md)

© 2026 Proxo. Wszelkie prawa zastrzeżone.

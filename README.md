# RasterBios

Emulator PlayStation 1 dla Windows x64. Projekt i realizacja **Proxo** przy współpracy z **Eggy**.

**[Pobierz RasterBios dla Windows x64](https://github.com/RasterBios-Team/RasterBios-Releases/releases/latest/download/RasterBios-Windows-x64.zip)** · [Wszystkie wydania i aktualizacje](https://github.com/RasterBios-Team/RasterBios-Releases/releases)

## Pierwsze uruchomienie

1. Rozpakuj cały plik **RasterBios-Windows-x64.zip** do jednego folderu.
2. Uruchom **RasterBios.exe**. Zostaw plik RasterBios.Core.exe w tym samym folderze.
3. W zakładce **Biblioteka** kliknij **Otwórz plik** i wybierz własny obraz gry. Jeśli masz pliki CUE i BIN, wskaż CUE.

Gry i BIOS Sony nie są dołączone. Na początek możesz użyć wbudowanego trybu startu HLE.
Jeśli system zgłosi brak MSVCP140 lub VCRUNTIME140, zainstaluj [Microsoft Visual C++ Redistributable x64](https://aka.ms/vc14/vc_redist.x64.exe).

[Instrukcja uruchomienia i sterowania](INSTRUKCJA_URUCHOMIENIA.md) · [Zapisy i zmiana płyt](INSTRUKCJA_ZAPISOW.md)

## Aktualizacje

Najnowszą wersję znajdziesz zawsze pod przyciskiem pobierania powyżej. Zamknij grę i launcher, a następnie rozpakuj nową wersję do osobnego folderu. Przed aktualizacją wykonaj kopię zapisów z katalogu `%LOCALAPPDATA%\RasterBios\saves`.

W sekcji **Assets** wybierz archiwum Windows. Automatyczne archiwa **Source code** zawierają tylko pliki tej strony i dokumentację. Kod emulatora pozostaje prywatny.

## Informacje o projekcie

[Jak działa RasterBios](ARCHITECTURE.md) · [Warunki korzystania](LICENSE) · [Biblioteki zewnętrzne](THIRD_PARTY_NOTICES.md)

© 2026 Proxo. Wszelkie prawa zastrzeżone.

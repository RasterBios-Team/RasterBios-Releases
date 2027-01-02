# Zapisy gry w RasterBios

## Jak zapisać stan gry

Jeśli RasterBios automatycznie przechodzi przez menu za pomocą nagranych klawiszy, **Ctrl+1-5**, **F5** i **F9** działają po ostatnim zdarzeniu nagrania. W trybie testowym `--sdl-replay-only` pozostają wyłączone przez całą sesję.

1. Uruchom grę z launchera **RasterBios**.
2. W dowolnym momencie, nawet w trakcie walki, wybierz slot skrótem **Ctrl+1**, **Ctrl+2**, **Ctrl+3**, **Ctrl+4** albo **Ctrl+5**. Domyślnie wybrany jest slot 1.
3. Naciśnij **F5**, żeby zapisać bieżący moment gry. Jeśli w slocie był już zapis, poprzedni plik trafi do kopii `.bak`.

## Jak wrócić do zapisanego momentu

1. Uruchom tę samą grę.
2. Wybierz slot, w którym zapisałeś stan, np. **Ctrl+2**.
3. Naciśnij **F9**. Gra wróci do zapisanego momentu.

Od wersji 0.2.0 uruchomienie gry z pliku stanu i wczytanie przez F9 zachowują
ten sam rytm próbkowania dźwięku. Jeśli odtwarzasz starsze nagranie przycisków,
gra może zareagować inaczej, szczególnie w wyścigach. Sam plik zapisu
nie wymaga konwersji.

RasterBios 0.3.0 odczytuje szybkie zapisy RBST od v1 do v22. Wersję pliku dobiera
automatycznie. Możesz nadal używać F5 i F9 bez konwertowania starszych stanów.

- **v15-v17** zachowują kolejno modulację wysokości dźwięku i stan generatora
  szumu SPU, płynne zmiany głośności oraz zmiany oczekujące na kolejną próbkę.
- **v18** przechowuje nagłówek ostatniego sektora CD-ROM dla polecenia GetlocL.
- **RBST v19** jest potrzebny, gdy rejestr GPUREAD przechowuje niezerową odpowiedź
  na zapytanie o ustawienia lub wersję GPU z grupy GP1(10h-1Fh). Po wczytaniu
  gra może odczytać tę samą wartość. W starszych stanach ta wartość wynosi zero.

W wersji 0.3.0 zapis wykonany w trakcie obsługi przerwania może
otrzymać format **RBST v20**. Pozwala on po F9 wrócić do wątku wybranego przez
grę. Wydanie 0.2.0 nie odczyta takiego pliku. Jeśli planujesz wrócić do 0.2.0,
zachowaj poprzedni slot lub zapisz grę na karcie pamięci w menu gry.

**RBST v21** zapisuje poziomy zakres obrazu ustawiony przez grę. Dzięki temu
po F9 widzisz tę samą szerokość obrazu, także w trakcie rozmowy przez Codec.
W starszym zapisie szerokość wynika
z trybu obrazu, dopóki gra ponownie nie ustawi zakresu wyświetlania.
Wydanie 0.2.0 nie odczytuje v21.

**RBST v22** zachowuje postęp trwającego transferu DMA4 do lub z pamięci
dźwięku. Po F9 transfer zakończy się w tym samym momencie emulacji.
Jeśli chcesz wrócić do
starszej wersji emulatora, zachowaj osobny slot lub skorzystaj z karty pamięci.

Numer wersji RBST dotyczy szybkich zapisów .rbstate. Karty pamięci .mcd
zachowują dotychczasowy format. Do sprawdzenia obrazu możesz osobno uruchomić
240p Test Suite PS1. Program testowy jest opcjonalny i nie jest częścią paczki.

Zapis sprzed v9 nie zawiera ustawień filtrów pogłosu. Po jego wczytaniu efekt wróci, gdy gra ponownie skonfiguruje pogłos. Nowsze formaty zachowują m.in. pogłos, oczekujące zdarzenia BIOS-u oraz stan kontrolerów, karty pamięci i sterownika płyty.

Przy aktualizacji rozpakuj **RasterBios.exe** i **RasterBios.Core.exe** z tego samego archiwum. Starszy launcher może pokazać „nieprawidłowy plik” przy poprawnym zapisie z nowszego rdzenia. Zachowaj kopię pliku i jego kopii zapasowej, zanim użyjesz ponownie F5 w tym slocie. Przed powrotem do starszego wydania zapisz postępy w grze na karcie pamięci.

## Jak wysłać szybki zapis innej osobie

1. Zamknij grę. W launcherze zaznacz jej tytuł i wybierz **Zapisy → Szybkie zapisy**.
2. Zaznacz właściwy slot i kliknij **Eksportuj plik**. Wyślij zapisany plik `.rbstate`.
3. Odbiorca wybiera tę samą grę w swoim launcherze, przechodzi do **Szybkie zapisy**, wybiera slot i klika **Importuj plik**.
4. Odbiorca uruchamia grę, wybiera slot skrótem **Ctrl+1-5** i wciska **F9**. Do wczytania potrzebuje zgodnego obrazu płyty i konfiguracji BIOS-u.

## Jak przenieść postępy z karty pamięci

Jeśli chcesz przenieść odblokowane postacie lub postępy ze zwykłego zapisu gry, użyj jej karty pamięci. Zapisz postępy w menu gry i zamknij ją. W launcherze wybierz **Zapisy → Karta pamięci gry → Eksportuj plik**. Przekaż plik `.mcd`. Odbiorca wybiera tę samą grę, importuje kartę w tej samej zakładce i wczytuje postępy z menu gry.

W tym samym oknie możesz zaimportować wspólną kartę z wcześniejszego wydania RasterBios. Domyślna ścieżka to `%LOCALAPPDATA%\RasterBios\memory-card.mcd`.

## Jak używać tej samej karty dla kilku płyt

1. Zapisz postępy w menu gry na pierwszej płycie i zamknij grę.
2. W launcherze zaznacz pierwszą płytę i otwórz **Zapisy → Karta pamięci gry**. Skopiuj widoczną ścieżkę istniejącej karty albo zapisz kopię przyciskiem **Eksportuj plik**.
3. Na każdej płycie, która ma korzystać z tej karty, wybierz **Wskaż wspólną kartę** i otwórz ten sam plik `.mcd` lub `.mcr`.
4. Uruchom odpowiednią płytę i wybierz odczyt postępu w menu gry. Gra może poprosić o płytę odpowiadającą wybranemu zapisowi.

**Użyj karty tej płyty** przywraca domyślną ścieżkę dla wybranej pozycji. Zmiana przypisania pozostawia oba pliki na dysku. Szybkie zapisy nadal należą do konkretnej płyty. W trybie wspólnej karty **F9** wczytuje stan gry z zachowaniem aktualnej zawartości karty.

Twórz szybkie zapisy po zakończeniu operacji na karcie w menu gry. Jeśli zawartość wspólnej karty się zmieniła, RasterBios odrzuci stan zapisany w trakcie takiej operacji.

## Zmiana płyty w trakcie gry

1. Poczekaj na prośbę gry o zmianę płyty. Jeśli chcesz mieć punkt powrotu, użyj **F5** przed zmianą.
2. Naciśnij **F6** w oknie gry w Windows. Gra i dźwięk zatrzymają się na czas wyboru. Wskaż obraz żądanej płyty tego samego wydania. Dla pary CUE/BIN wybierz **CUE**. Anulowanie pozostawia poprzednią płytę w napędzie.
3. Po wyborze lub anulowaniu gra wróci do poprzedniego stanu. Jeśli przed **F6** była włączona pauza, naciśnij **Spację**, żeby wznowić grę i pozwolić napędowi dokończyć zmianę. W Alone in the Dark po pojawieniu się **Press Start** naciśnij **Enter**.
4. Zapisuj postęp w menu gry. Karta pozostaje podłączona do końca sesji. Aby później odczytać ją po uruchomieniu drugiej płyty bezpośrednio, przypisz obu płytom tę samą kartę w launcherze.

**F5 i F9** są zablokowane podczas zmiany oraz po włożeniu płyty o innym identyfikatorze. Wrócą po ponownym włożeniu płyty startowej. Aby korzystać ze slotów drugiej płyty, uruchom ją osobno i wczytaj zapis z karty. **F6** działa w grze na żywo, przy wyłączonym odtwarzaniu taśmy wejścia.

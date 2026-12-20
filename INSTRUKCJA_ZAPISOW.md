# Zapisy gry w RasterBios

## Jak zapisać stan gry

1. Uruchom grę z launchera **RasterBios**.
2. W dowolnym momencie, nawet w trakcie walki, wybierz slot skrótem **Ctrl+1**, **Ctrl+2**, **Ctrl+3**, **Ctrl+4** albo **Ctrl+5**. Domyślnie wybrany jest slot 1.
3. Naciśnij **F5**, żeby zapisać bieżący moment gry. Jeśli w slocie był już zapis, poprzedni plik trafi do kopii `.bak`.

## Jak wrócić do zapisanego momentu

1. Uruchom tę samą grę.
2. Wybierz slot, w którym zapisałeś stan, np. **Ctrl+2**.
3. Naciśnij **F9**. Gra wróci do zapisanego momentu.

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

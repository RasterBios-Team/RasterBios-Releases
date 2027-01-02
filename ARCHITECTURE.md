# Jak działa RasterBios

**Wersja 0.3.0 · Windows x64**

Projekt i realizacja **Proxo** przy współpracy z **Eggy**

RasterBios odtwarza działanie konsoli PlayStation na komputerze. Gra wykonuje
swój oryginalny program, odczytuje sektory płyty i wysyła polecenia do
emulowanych urządzeń. RasterBios zamienia te polecenia na obraz i dźwięk.

## Od wyboru gry do pierwszej klatki

**RasterBios.exe** obsługuje bibliotekę, ustawienia i wybór karty pamięci.
Po wybraniu gry uruchamia **RasterBios.Core.exe**. Ten drugi proces wykonuje
program gry, odbiera sterowanie i odpowiada za obraz oraz dźwięk.

Poniższy schemat pokazuje główne drogi przepływu danych.

```mermaid
flowchart TD
    Disc["Obraz płyty"] --> CD["Napęd CD-ROM"]
    CD -->|Dane gry| RAM["Pamięć RAM"]
    RAM <--> CPU["Procesor R3000A"]
    Pad["Pad lub klawiatura"] --> CPU
    CPU <--> GTE["Geometria i oświetlenie"]
    CPU <--> BIOS["Usługi BIOS"]
    CPU -->|Polecenia graficzne| GPU["GPU PlayStation"]
    RAM -->|DMA| GPU
    GPU --> Raster["Rasteryzacja CPU lub CPU + GPU"]
    Raster --> Screen["Obraz na ekranie"]
    CD -->|Dźwięk XA i CD-DA| SPU["Układ dźwiękowy SPU"]
    CPU -->|Sterowanie głosami| SPU
    SPU --> PCM["Kolejka PCM i wyjście audio"]
```

## Procesor i czas emulacji

Interpreter wykonuje instrukcje MIPS procesora **R3000A**. Uwzględnia m.in.
opóźniony wynik odczytu z pamięci oraz instrukcję wykonywaną po skoku, zanim
procesor przejdzie pod nowy adres. Od tej kolejności zależy, jakie wartości
gra odczyta z rejestrów.

Procesor korzysta z 2 MiB głównej pamięci RAM. Koprocesor **GTE** przelicza
współrzędne wierzchołków, rzutuje je na ekran i wykonuje obliczenia oświetlenia.
Kontroler **DMA** przenosi dane między pamięcią a urządzeniami. Może na przykład
przekazać do GPU przygotowaną przez grę listę poleceń rysowania.

Rdzeń mierzy czas w cyklach emulowanej maszyny. Pomiędzy zdarzeniami może
rozliczyć kilka cykli razem. Gdy nadchodzi zdarzenie, takie jak przerwanie
licznika, ważna jest kolejność, w jakiej urządzenia i procesor je obsłużą.

## Start gry i HLE BIOS

RasterBios zawiera własną implementację wybranych usług BIOS-u. W trybie
**HLE** (ang. *high-level emulation*) rdzeń rozpoznaje wywołania systemowe gry
i odtwarza ich skutki w pamięci i rejestrach konsoli. Obsługuje w ten sposób
m.in. zdarzenia, przerwania i dostęp do karty pamięci.

Start hybrydowy pozwala uruchamiać obsługiwane gry bez pliku BIOS-u Sony.
Zakres zaimplementowanych usług wpływa na zgodność z poszczególnymi tytułami.
W ustawieniach można też wskazać własny obraz BIOS-u.

## Jak powstaje obraz

GPU PlayStation odbiera polecenia rysowania trójkątów, prostokątów i linii.
Rasteryzacja ustala, które piksele zajmuje figura i jaki kolor ma każdy z nich.
Kolejność ma znaczenie, szczególnie gdy gra nakłada cień na narysowane już tło.

| Tryb | Podział pracy |
|---|---|
| **CPU** | Procesor komputera oblicza piksele. SDL prezentuje obraz w oknie gry. |
| **CPU + GPU** | Procesor przygotowuje polecenia, a zgodne partie figur przetwarzają programy obliczeniowe Direct3D 11 na karcie graficznej. Rdzeń zachowuje też możliwość rysowania na CPU. |

Gra może sprawdzić ustawienia GPU poleceniami GP1(10h-1Fh). Indeksy 2-5
zwracają okno tekstury, narożniki obszaru rysowania lub przesunięcie.
Indeks 7 zwraca rewizję 2, a 8 zwraca zero. Pozostałe indeksy zachowują
poprzednią odpowiedź. Odczyt danych z VRAM ma pierwszeństwo. Format RBST v19
zachowuje niezerową odpowiedź w rejestrze GPUREAD.

### Co zmienia rozdzielczość HD

Gra nadal korzysta z pamięci obrazu **VRAM o rozmiarze 1 MiB** (1024 × 512
słów po 16 bitów). Przechowuje w niej m.in. tekstury, palety i narysowane
klatki. Gra może ponownie odczytać te dane, dlatego ich układ musi pozostać
zgodny z oczekiwaniami programu.

W trybie HD karta graficzna przechowuje dodatkowy obraz, w którym geometria
jest rysowana z większą liczbą próbek. Na przykład ukośny brzeg drogi w 1080p
może być gładszy, podczas gdy liście palmy w oddali nadal mają widoczne
kwadratowe piksele. Szczegóły liści pochodzą z oryginalnej tekstury gry.

Tryby **720p, 1080p i 1440p** wymagają zgodnej karty z obsługą Direct3D 11,
rasteryzacji **CPU + GPU** i prezentacji **Bezpośrednio na GPU**.
Możesz wybrać kartę w ustawieniach lub pozostawić wybór automatyczny.
Rasteryzacja i bezpośrednia prezentacja korzystają z tej samej karty.
Rozdzielczość renderowania określa szczegółowość geometrii. Rozmiar okna
i pełny ekran określają, jak gotowy obraz zostanie pokazany na monitorze.

### Porównanie PS1 i HD

W trybie HD klawisz **F7** pokazuje obok siebie natywny obraz PS1 i tę samą
scenę w wyższej rozdzielczości. Filtr CRT i linia podziału zmieniają obraz
wyjściowy. Nie modyfikują pamięci obrazu emulowanej konsoli.

Na Intel UHD (8086:4688) przy renderowaniu 720p i 1080p renderer może
odświeżyć tylko zmienione obszary po transferze pamięci obrazu.
Jeśli nie ma pewności, które dane pozostały aktualne, odświeża całość.

## Dźwięk i odtwarzanie filmów

Układ **SPU** obsługuje 24 głosy. Dekoduje próbki ADPCM, zmienia głośność
każdego głosu w czasie i miesza kanały stereo. Dźwięk strumieniowany z płyty
w formacie XA-ADPCM i ścieżki CD-DA z obrazów CUE/BIN trafiają do wspólnego
miksu. Rdzeń stosuje interpolację Gaussa i obsługuje pogłos SPU. Głos może
korzystać ze wspólnego generatora szumu lub modulować wysokość następnego głosu.
Za dekodowanie obrazu w sekwencjach filmowych odpowiada **MDEC**.

Na każdą próbkę stereo przypada 768 cykli maszyny. Zmiany głośności kanałów
i całego miksu wchodzą w życie na granicy próbki. Jeśli zapis powstał po
640 cyklach od poprzedniej próbki, do następnej pozostaje 128 cykli.
Tak samo działa wczytanie przy starcie i użycie **F9** w trakcie gry.

Rdzeń przekazuje próbki stereo PCM do kolejki z częstotliwością 44,1 kHz.
Urządzenie audio pobiera je porcjami. Krótki zastój emulacji może opróżnić
kolejkę, nawet jeśli średnia liczba klatek obrazu na sekundę jest wysoka.
Opcja **Stabilne audio** zwiększa początkowy zapas dźwięku o około 32 ms.
Pomaga przetrwać krótkie opóźnienia kosztem większej latencji dźwięku.

## Obrazy płyt i zmiana nośnika

Wirtualny napęd udostępnia grze sektory płyty. RasterBios odczytuje potrzebne
dane na żądanie, dzięki czemu nie musi trzymać całej płyty w pamięci RAM.

| Format | Jak emulator odczytuje dane |
|---|---|
| CUE i BIN | Plik CUE opisuje układ ścieżek i wskazuje pliki z danymi. Gdy masz komplet CUE/BIN, otwórz CUE. |
| BIN, IMG, ISO | Emulator odczytuje sektory bezpośrednio z obrazu. W ISO rozpoznaje też sektory o rozmiarze 2352 bajtów. |
| PBP, CHD | Emulator pobiera bloki zawierające żądane sektory, w razie potrzeby je rozpakowuje i zachowuje część w pamięci podręcznej. |

W części obrazów CHD ścieżka opisana jako Mode 1 zawiera sektory Mode 2 XA.
RasterBios sprawdza nagłówek sektora i deskryptor systemu plików, żeby
odnaleźć dane bez modyfikowania obrazu. Podczas odczytu polecenie **GetlocL**
zwraca grze nagłówek ostatniego zdekodowanego sektora. Szybki zapis RBST v18
zachowuje ten nagłówek.

Podczas gry **F6** pozwala zmienić płytę. Rdzeń odtwarza otwarcie pokrywy
napędu, wymianę nośnika i ponowne uruchomienie napędu. Gra zachowuje stan
w pamięci, a karta pamięci pozostaje podłączona.

## Dwa sposoby zapisywania postępu

| Karta pamięci (`.mcd`) | Szybki zapis (`.rbstate`) |
|---|---|
| Gra zapisuje postęp według własnych reguł. | Emulator utrwala stan maszyny, m.in. rejestry procesora, pamięć i stan urządzeń. |
| Zapis odczytujesz z menu gry. | **F5** zapisuje, **F9** wczytuje, a **Ctrl + 1-5** wybiera slot. |
| Możesz przypisać tę samą kartę kilku płytom gry. | Sloty są powiązane z konkretną płytą. Format ma numer wersji i sumę kontrolną CRC32. |

Jeśli po zmianie płyty chcesz później uruchomić drugą płytę bezpośrednio,
przypisz obu płytom wspólną kartę i zapisz postęp z menu gry. Po włożeniu
płyty o innym identyfikatorze szybkie zapisy są zablokowane do powrotu
do płyty startowej. [Instrukcja zapisów i zmiany płyty](INSTRUKCJA_ZAPISOW.md)

## Biblioteki i technologie

| Składnik | Rola w RasterBios |
|---|---|
| SDL2 | Okno gry, klawiatura, kontrolery, dźwięk i prezentacja obrazu w trybie SDL |
| Direct3D 11 i DXGI | Obliczenia na GPU i prezentacja obrazu w Windows |
| zlib | Dekompresja danych i obliczanie sum CRC32 |
| libchdr | Odczyt obrazów CHD |
| Zstandard, LZMA SDK i dr_flac | Dekompresja danych w obsługiwanych wariantach CHD |

[Biblioteki i ich licencje](THIRD_PARTY_NOTICES.md) · [Instrukcja uruchomienia](INSTRUKCJA_URUCHOMIENIA.md)

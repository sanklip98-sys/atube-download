# ATube dla Windows

**ATube** to aplikacja dla Windows tworzona przede wszystkim z myślą o osobach
niewidomych. Jej główną funkcją jest audiodeskrypcja filmów YouTube: wybrana
usługa AI przygotowuje krótkie opisy obrazu, które czytnik ekranu odczytuje
na żądanie lub automatycznie podczas odtwarzania. Opisy można też zapisać
jako pliki SRT i TXT obok pobranego filmu.

ATube pozwala również wyszukiwać i odtwarzać filmy, pobierać MP4 i MP3 oraz
czytać i eksportować napisy. Program obsługuje się klawiaturą i czytnikiem
ekranu. Audiodeskrypcja wymaga skonfigurowania własnej usługi AI i może
wiązać się z opłatami.

## Co można zrobić

- Wyszukiwać i odtwarzać filmy YouTube oraz poruszać się po programie klawiaturą.
- Pobierać pojedyncze filmy jako MP4 lub dźwięk jako MP3. Menedżer pobierania
  obsługuje kolejkę adresów pojedynczych filmów.
- Czytać bieżące napisy czytnikiem ekranu i eksportować je do TXT lub DOCX.
- Włączyć ręczne lub automatyczne opisy scen przez wybraną usługę AI.
  Ta funkcja wymaga własnej konfiguracji API i może generować koszty.
- Zarządzać playlistami i subskrypcjami oraz dostosować skróty klawiaturowe,
  wygląd i sterowanie przełącznikami.

[Szczegółowy przewodnik po polsku](PRZEWODNIK.md) ·
[User guide in English](USER-GUIDE.en.md) ·
[Zgłoś problem lub zaproponuj zmianę](https://github.com/sanklip98-sys/atube-download/issues)

## Pobieranie

[Pobierz instalator ATube 1.4.56 dla Windows](https://github.com/sanklip98-sys/atube-download/releases/download/v1.4.56/atube-Setup.exe)

[Najnowsze wydanie](https://github.com/sanklip98-sys/atube-download/releases/latest)

Starsze wydania i ich instalatory zostały wycofane. Dostępne jest wydanie
1.4.56; poniższa historia zmian pozostaje do wglądu.

Wersja: **1.4.56**. Instalator: `atube-Setup.exe`, 216034292 bajtów.

To wydanie zawiera jeden instalator z deinstalatorem. Instalacja domyślnie
korzysta z Program Files i wymaga potwierdzenia UAC. Skróty pulpitu i menu
Start wybiera się w instalatorze; folder Start zawiera ATube, Listę zmian
i Odinstaluj. Program i instalator nie mają podpisu wydawcy Authenticode;
Windows może wyświetlić ostrzeżenie o nieznanym wydawcy. Kod źródłowy jest
przechowywany w prywatnym repozytorium.

SHA-256 instalatora:

`2FBF9095AE59E3A93424BEDAE4FCE21DE8F3845E82B99D2C94A3BCDBBD2EBE43`

## Zmiany w 1.4.56 i od poprzedniego wydania publicznego

- Instalator zawiera wyłącznie podręcznik użytkownika, bez dokumentacji
  wewnętrznej. Aktualizacja usuwa trzy stare dołączone dokumenty techniczne;
  własne pliki i ustawienia pozostają zachowane.
- Poprawiono zmianę filtra podczas pobierania i zachowanie filtra filmów
  przy sortowaniu według daty.
- W instalatorze można wybrać dostawcę audiodeskrypcji. Pierwsze uruchomienie
  pomaga skonfigurować klucz API; istniejąca konfiguracja jest zachowywana.
- Poprawiono wyświetlanie nazw urządzeń audio i ograniczono zawartość
  diagnostyki yt-dlp w logach.

Aktualizacja z publicznej wersji 1.4.52 prowadzi bezpośrednio do 1.4.56.

## Zmiany w 1.4.52 i od poprzedniego wydania publicznego

- Naprawiono błąd odtwarzania wynikający z próby zapisu plików tymczasowych
  yt-dlp w chronionym katalogu Program Files. Każde wywołanie ma własny
  zapisywalny katalog roboczy. Użytkowniczka potwierdziła odtworzenie filmu.
- Instalator zawiera yt-dlp 2026.12.12 i własny Node.js; nie trzeba ich
  instalować oddzielnie.
- Dodano deinstalator i Listę zmian dostępną z menu Start oraz wybór skrótów
  podczas instalacji. Dane użytkownika pozostają w jego profilu Windows.
- Poprawiono listę wyjść audio, w tym wykrywanie aktywnych urządzeń wirtualnych.
- Głośność i prędkość są w `F4 → Odtwarzanie`. Dodatkowe skróty tempa:
  `[` wolniej, `]` szybciej, `=` normalne tempo.
- Usunięto puste kroki nawigacji z menu kontekstowego filmu.
- Skrócono i dostrojono dźwięki pisania oraz poprawiono reakcję na szybkie wpisywanie.
- Poprawiono ponawianie z ustawioną sesją Google przy braku formatu i pamięć
  podręczną odtwarzania. Zewnętrzna kontrola YouTube może nadal wymagać ważnej sesji.

Poprzednie wydanie publiczne miało numer 1.4.44. Wersje pośrednie testowano
prywatnie; aktualizacja przechodzi bezpośrednio do 1.4.52. Numer 1.4.52
oznacza ten sam instalator w wydaniu prywatnym i publicznym.

## Zmiany w 1.4.44

- Program rozróżnia kontrolę antybotową YouTube od prawdziwego wymagania
  zalogowania lub potwierdzenia wieku. Po przejściowym błędzie antybotowym
  ponawia operację bez cookies, zamiast błędnie zgłaszać blokadę wieku.
- W `F4 → Google` można zaimportować tekstowy plik cookies w formacie Netscape.
  Dane są walidowane i zapisywane dla bieżącego konta Windows w zaszyfrowanym
  magazynie DPAPI. Po imporcie przeglądarka nie jest potrzebna do obsługi
  filmów wymagających zalogowanej sesji.
- Odtwarzanie, pobieranie, napisy i klatki audiodeskrypcji korzystają z tego
  samego bezpiecznego mechanizmu ponowień. Wykryte Node.js lub Deno jest
  przekazywane również podczas używania cookies.
- Rzeczywista próba potwierdziła rozwiązanie filmu z ograniczeniem wieku bez
  otwierania przeglądarki i bez odtwarzania materiału. Wartości cookies nie są
  zapisywane w logach ani dołączane do instalatora.

## Zmiany w 1.4.43

- NVDA może czytać bieżące napisy bez osobnego dodatku. ATube korzysta ze
  standardowych zdarzeń dostępności Windows, więc nie wymaga biblioteki ani
  wtyczki specyficznej dla jednego czytnika ekranu.
- Menu odtwarzania zawiera polecenia **Eksportuj napisy do TXT** oraz
  **Eksportuj napisy do DOCX**. Pliki trafiają do podfolderu `napisy export`
  w katalogu pobierania, a istniejące pliki nie są nadpisywane.
- Aktualizator przeszedł na podpisany kanał `latest-v2.json` i nowy klucz
  RSA-3072. Historyczny `latest.json` pozostaje bez zmian dla starszych
  klientów, których nie można bezpiecznie przełączyć bez dawnego klucza.

## Zmiany w 1.4.41

- Po poprawnym zakończeniu zwykłej instalacji lub aktualizacji ATube uruchamia
  nową wersję dopiero po zamknięciu komunikatu końcowego. Tryb cichy,
  wewnętrzny tryb testowy instalatora `--portable` i `--no-launch` nie
  uruchamiają programu.
- Wersja 1.4.42 była nieopublikowanym buildem roboczym i została zastąpiona
  przez 1.4.43 oraz 1.4.44.

Finalny instalator przeszedł 36/36 zwykłych zestawów testów, 11/11 po
obfuskacji i 11/11 na dokładnym EXE z pakietu. Zestaw bezpieczeństwa wykonał
102 kontrole. Sprawdzono podpis manifestu, instalację w odizolowanym folderze,
zawartość pakietu, rzeczywiste pobranie MP4 bez odtwarzania oraz zgodność
zainstalowanego EXE z buildem.

## Zmiany w 1.4.40

- ATube automatycznie próbuje wznowić film, gdy VLC niespodziewanie zgłosi
  zakończenie albo błąd daleko przed prawdziwym końcem materiału. Program
  pobiera świeży adres strumienia, tworzy nową instancję odtwarzacza i wraca
  do zapamiętanego czasu.
- Naprawa nie uruchamia się przy prawdziwym końcu filmu, pauzie, ręcznym
  zatrzymaniu ani zmianie filmu. Liczba prób jest ograniczona, aby nie
  powstała pętla.
- Nowy odtwarzacz zachowuje głośność filmu, tempo, urządzenie, tryb kanałów,
  napisy i stan audiodeskrypcji. Sukces lub wyczerpanie prób jest oznajmiane
  przez wspólny kanał komunikatów dostępności.
- Dedykowany test odzyskiwania przeszedł 102/102 kontrole, pełny zwykły zestaw
  36/36, a obfuskowany 11/11. Sprawdzono instalację w odizolowanym folderze,
  aktualizację z dokładnej 1.4.39, podpis manifestu i zawartość pakietu.
  Próba na filmie wywołującym naturalne przedwczesne zakończenie pozostaje
  do wykonania podczas zwykłego używania programu.

## Zmiany w 1.4.39

- Zmiana prędkości nie używa już starego filtra VLC `scaletempo`, który
  powodował szorstkie, podwojone brzmienie. Zastąpił go filtr `atempo` z
  FFmpeg 9.0.1, zachowujący naturalną wysokość głosu.
- Dotychczasowy zakres od `0,5×` do `2,0×` i sposób sterowania pozostają bez
  zmian. Użytkowniczka odsłuchała zainstalowaną wersję na prawdziwym filmie
  i potwierdziła czysty głos przy `0,9×` oraz `1,1×`.
- Pakiet zawiera wymagane informacje licencyjne LGPL, źródła użytej wersji
  FFmpeg i źródła adaptera. Numer 1.4.38 był wyłącznie lokalnym kandydatem
  diagnostycznym i nie został wydany.

## Zmiany w 1.4.37

- Automatyczna i ręczna audiodeskrypcja pobiera klatkę bezpośrednio z
  osadzonego odtwarzacza, dlatego nie otwiera już dodatkowego okna VLC.
- Awaryjny proces przygotowujący klatkę działa bez dźwięku i kieruje obraz do
  ukrytego obszaru ATube. Użytkowniczka potwierdziła poprawkę na filmie z
  automatyczną audiodeskrypcją.

## Zmiany w 1.4.36

- `Ctrl + strzałka lewo/prawo` zatwierdza skok po puszczeniu strzałki, nawet
  gdy `Ctrl` pozostaje wciśnięty. Usuwa to dodatkowe około 700 ms oczekiwania
  przed wznowieniem po przewinięciu.
- Przytrzymanie strzałki nadal sumuje powtórzenia do jednego skoku VLC, a
  zabezpieczenie czasowe pozostaje na wypadek utraty stanu klawisza.

## Zmiany w 1.4.35

- `Ctrl + Shift + H` otwiera niemodalne **Centrum komunikatów** z historią do
  200 informacji i błędów z bieżącej sesji. Strzałki czytają listę,
  `Ctrl + C` kopiuje wybrany wpis, a `Escape` zamyka okno.
- Nowe komunikaty korzystają ze wspólnego kanału alertów dostępności. Historia
  napisów pozostaje osobna, aby nie wypierać ważniejszych informacji.

## Zmiany w 1.4.34

- **Wzmocnienie głośności działa naprawdę i sięga 500%.** Pomiar na
  rzeczywistym dźwięku (PCM) wykazał, że dotychczasowa metoda z korektorem
  libVLC zwracała sukces, ale nie zmieniała amplitudy — poziomy 101–400%
  brzmiały jak 100%. Nowa metoda wzmacnia realnie: 500% oznacza pięciokrotną
  amplitudę względem 100% (około +14 dB), wyłącznie w odtwarzaniu ATube.
- Pole w `F4 → Dźwięk` nazywa się teraz **Włącz wzmocnienie głośności
  odtwarzania do 500%**. Zapis, domyślne wyłączenie, ograniczenie do 100%
  po wyłączeniu oraz komunikat „Wzmocnienie aktywne" pozostają bez zmian.
- Poziomy powyżej 100% mogą być bardzo głośne, zniekształcać dźwięk i
  uszkodzić słuch lub sprzęt; zwiększaj je stopniowo. Wzmocnienie nie zmienia
  głośności systemowej, miksera, urządzenia ani NVDA.
- Zwykły zestaw testów 34/34, po obfuskacji 10/10 (wzmocnienie 52 kontroli
  zwykłe i 36 po obfuskacji), testy Python 19 + 2 + 8 + 3, backend zgłoszeń
  i most dyskusji przeszły; `npm audit` zgłosił 0 podatności. Instalacja
  w odizolowanym folderze potwierdziła zgodność pliku aplikacji z wydaniem.

## Zmiany w 1.4.33

- W `F4 → Sterowanie → Krok przewijania` można wybrać każdą wielokrotność
  5 sekund od **5 sekund** do dotychczasowej granicy **5 minut**. Lista ma
  60 pozycji, a domyślne 10 sekund pozostaje bez zmian. Wybrana wartość działa
  z `Ctrl + strzałka lewo/prawo`, własnymi skrótami i przełącznikami.
- Uwzględniono poprawkę 1.4.32: nazwy dostępne przycisków Zapisz, Anuluj i
  Szukaj nie zawierają już słowa „przycisk”. Czytnik może dzięki temu ogłosić
  natywną rolę kontrolki raz, bez powtórzenia „przycisk”.
- Pozostaje dostępne opcjonalne **Wzmocnienie głośności** (od 1.4.34 do 500%,
  realnie wzmacniające; patrz wyżej). Jest domyślnie wyłączone i działa tylko
  wewnątrz odtwarzania VLC w ATube. Nie zmienia głośności systemu, miksera,
  urządzenia ani NVDA. Poziomy powyżej 100% mogą być bardzo głośne i uszkodzić
  słuch lub sprzęt; zwiększaj je stopniowo.
- Gotowy instalator przeszedł 34/34 zwykłe zestawy testów, 10/10 po
  obfuskacji i 11/11 na dokładnym EXE z instalatora. Sprawdzono czystą
  instalację, aktualizację z 1.4.32, podpis manifestu i rzeczywiste pobranie
  MP4 z obrazem i dźwiękiem. Nie wykonywano głośnego odsłuchu ani odsłuchu
  tej wersji z NVDA.

## Ważniejsze wcześniejsze zmiany

- Dodano sterowanie jednym lub dwoma przełącznikami klawiaturowymi.
  Zakładka `F4 → Przełączniki` udostępnia profile urządzeń, rozpoznawanie
  klawiszy, regulowane skanowanie i panel obsługi programu. Funkcja jest
  domyślnie wyłączona; `Ctrl+Shift+F12` otwiera panel.
- Audiodeskrypcja może korzystać z własnego serwera zgodnego z OpenAI.
  Obsługiwane są Chat Completions i Responses, osobny klucz chroniony DPAPI
  oraz test połączenia i rozpoznawania obrazu. Model musi obsługiwać obrazy.
- Dodano własne skróty klawiaturowe i opcjonalny układ jednej ręki,
  numerowanie 89 opcji w 15 zakładkach, kontrast, powiększenie i dodatkowe
  poprawki fokusu oraz komunikatów czytnika ekranu.
- Instalator przeszedł instalację w odizolowanym folderze i aktualizację z 1.4.28.
  Testy fizycznych przełączników, rzeczywistego własnego serwera AI i odsłuch
  tej wersji z NVDA pozostają do wykonania przez użytkownika.

- Po zamknięciu menu podczas odtwarzania fokus wraca do wcześniej aktywnej
  listy lub odtwarzacza. Escape i Alt w menu nie zatrzymują filmu. Poprawka
  obejmuje też powrót po zapisaniu i anulowaniu ustawień.
- `Ctrl+I` otwiera opis filmu. Program uzupełnia tytuł, kanał i opis również
  dla filmu otwartego z linku. Można włączyć ogłaszanie kanału po tytule.
- Nieudany zapis ustawień zachowuje poprzedni plik i zgłasza błąd przez
  mechanizm ogłoszeń czytnika ekranu. Poprawiono kończenie procesów
  pomocniczych po przekroczeniu czasu i przywracanie plików po błędzie instalacji.
- Wzmocniono ochronę kluczy API oraz maskowanie danych w logach i błędach.
  Importowane cookies są przechowywane w zaszyfrowanej postaci dla bieżącego
  konta Windows. Oryginalny eksport wskazany przez użytkownika pozostaje na dysku.
- Program sprawdza zatwierdzoną sumę yt-dlp przed uruchomieniem. Wersja
  2026.11.23 jest dołączona do instalatora; kolejne wersje pomocnika będą
  dostarczane z aktualizacjami ATube.
- Od wersji 1.4.21 aktualizator sprawdza podpis manifestu ATube oraz sumę
  instalatora. Przekierowania pobierania wymagają HTTPS.

## Instalacja i dokumentacja

Uruchom instalator, aby zainstalować program lub zaktualizować wcześniejszą
wersję. VLC, yt-dlp i własny Node.js są dołączone do instalatora.
Instrukcję i pozostałe dokumenty Word znajdziesz po instalacji w folderze
`Dokumentacja` obok programu. Pomoc klawiaturowa jest dostępna przez `F1`,
a ustawienia przez `F4`.

Instalator i program nie mają jeszcze podpisu wydawcy Authenticode.
Podpis manifestu aktualizacji jest odrębnym zabezpieczeniem. Windows może
wyświetlić informację o nieznanym wydawcy.

W 1.4.52 przeszło m.in. 15 kontroli katalogu roboczego i 7 dodatkowych kontroli
tego mechanizmu w gotowym zabezpieczonym EXE, 51 kontroli procesów oraz 102
kontrole bezpieczeństwa EXE. Sprawdzono też ustawienia, skróty, urządzenia,
menu i zgodność instalacji. Użytkowniczka potwierdziła odtwarzanie po poprawce.
Pełnych testów widocznych okien nie ponawiano podczas jej pracy.

## Zasady publikacji

Repozytorium zawiera README, dwa przewodniki użytkownika, historyczny
`latest.json` i bieżący, podpisany `latest-v2.json`. Do wydania dołączany jest instalator. Kod źródłowy,
testy, skrypty budowania i dane użytkownika pozostają poza tym repozytorium.
Instalator zawiera potrzebne biblioteki, zasoby, licencje i dokumentację.

Archiwa „Source code” tworzone automatycznie przez GitHub zawierają wyłącznie
publiczne pliki informacyjne i manifest. Pliki wykonywalne nadal mogą być
analizowane; podpisy i obfuskacja nie gwarantują niemożności dekompilacji.

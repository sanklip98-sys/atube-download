# atube

ATube dla Windows — wyszukiwanie, odtwarzanie i pobieranie filmów YouTube,
obsługa klawiaturą i czytnikiem ekranu oraz opcjonalna audiodeskrypcja AI.

## Pobieranie

[Pobierz instalator ATube 1.4.40 dla Windows](https://github.com/sanklip98-sys/atube-download/releases/download/v1.4.40/atube-Setup.exe)

[Najnowsze wydanie](https://github.com/sanklip98-sys/atube-download/releases/latest)

Wersja: **1.4.40**. Instalator: `atube-Setup.exe`, 178811159 bajtów.

SHA-256 instalatora:

`61650A41691D20132B84A321641956CD91EFE5B3349D7760FC3F510F76FCC6DE`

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
  36/36, a obfuskowany 11/11. Sprawdzono czystą instalację przenośną,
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
  przenośna instalatora potwierdziła zgodność pliku aplikacji z wydaniem.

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
- Instalator przeszedł czystą instalację przenośną i aktualizację z 1.4.28.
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
wersję. Do działania yt-dlp potrzebny jest Node.js lub Deno. VLC jest dołączony.
Instrukcję i pozostałe dokumenty Word znajdziesz po instalacji w folderze
`Dokumentacja` obok programu. Pomoc klawiaturowa jest dostępna przez `F1`,
a ustawienia przez `F4`.

Instalator i program nie mają jeszcze podpisu wydawcy Authenticode.
Podpis manifestu aktualizacji jest odrębnym zabezpieczeniem. Windows może
wyświetlić informację o nieznanym wydawcy.

Przeszły testy automatyczne aplikacji, zabezpieczeń, instalacji, aktualizacji,
fokusu oraz rzeczywistego pobrania MP4 z obrazem i dźwiękiem. Nie wykonywano
nowych płatnych żądań AI ani pełnego odsłuchu tej wersji z NVDA/JAWS.

## Zasady publikacji

Repozytorium zawiera tylko `README.md` i `latest.json`. Do wydania dołączany
jest instalator. Kod źródłowy, testy, skrypty budowania i dane użytkownika
pozostają poza tym repozytorium. Instalator zawiera potrzebne biblioteki,
zasoby, licencje i dokumentację.

Archiwa „Source code” tworzone automatycznie przez GitHub zawierają wyłącznie
publiczne pliki informacyjne i manifest. Pliki wykonywalne nadal mogą być
analizowane; podpisy i obfuskacja nie gwarantują niemożności dekompilacji.

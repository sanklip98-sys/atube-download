# ATube 1.4.56 — przewodnik użytkownika

[Strona pobierania i instrukcje](https://github.com/sanklip98-sys/atube-download)

## Wymagania i instalacja

ATube działa w Windows 10 i 11 oraz wymaga internetu. Instalator zawiera VLC.
yt-dlp i własny Node.js są dołączone; nie trzeba ich instalować oddzielnie.
Chrome lub Edge jest potrzebny do połączenia konta w menedżerze playlist.

Pobierz `atube-Setup.exe` z [wydania 1.4.56](https://github.com/sanklip98-sys/atube-download/releases/tag/v1.4.56)
i uruchom go. Wybierz skróty pulpitu i menu Start podczas instalacji.
Domyślna lokalizacja programu to `C:\Program Files\ATube`; zatwierdź UAC.
Folder Start zawiera ATube, Listę zmian tylko do odczytu i Odinstaluj.
Dane i ustawienia pozostają w `%LOCALAPPDATA%\atube`.
Instalator może pokazać ostrzeżenie Windows o nieznanym wydawcy, ponieważ nie
ma podpisu Authenticode. Suma SHA-256 jest podana na stronie pobierania.

Dokumentację znajdziesz w folderze programu, w podfolderze Dokumentacja.
Aktualizacja usuwa stare dołączone dokumenty techniczne i zachowuje własne
pliki użytkownika. Listę zmian otworzysz z menu Start.

## Pierwsze kroki i klawiatura

1. Wpisz tytuł lub temat w polu **Szukaj**. Po wyjściu z pola program rozpocznie
   wyszukiwanie.
2. Naciskaj `Tab`, aby przejść przez filtr, sortowanie i listę wyników.
3. Na liście użyj strzałek góra/dół, a `Enter` uruchomi wybrany film.
4. `Spacja` wstrzymuje i wznawia odtwarzanie. Strzałki lewo/prawo zmieniają
   głośność filmu, a `Ctrl + strzałka lewo/prawo` przewija film.

| Klawisz | Działanie |
| --- | --- |
| `F1` | Pomoc z pełną listą skrótów |
| `F4` | Ustawienia |
| `[` / `]` / `=` | Wolniej / szybciej / normalne tempo, poza polami tekstowymi |
| `Lewy Alt` | Menu programu |
| `Ctrl + P` | Menedżer pobierania |
| `Ctrl + Shift + D` | Okno pobierania bieżącego filmu |
| `Ctrl + Shift + M` | To samo okno z wybranym MP3 |
| `Ctrl + Alt + D` | Pobieranie MP4 z zaznaczoną audiodeskrypcją |
| `Ctrl + Shift + W` | Okno historii napisów |
| `Ctrl + D` | Ręczny opis bieżącej sceny, po konfiguracji AI |
| `Ctrl + Shift + H` | Centrum komunikatów bieżącej sesji |
| `Ctrl + 7` | Włączenie lub wyłączenie ekranu prywatnego |

Własne skróty można włączyć w `F4 → Skróty klawiaturowe`. Program ma również
ustawienia kontrastu, powiększenia i sterowania przełącznikami.
Głośność i prędkość odtwarzania zmienisz w `F4 → Odtwarzanie`.
Wzmocnienie powyżej 100%, do 400%, zwiększa poziom odtwarzanego filmu;
wysokie ustawienia mogą powodować zniekształcenia. Filtr wyników można
zmieniać również podczas pobierania; program uzupełni ostatni wybór.

## Pobieranie i napisy

`Ctrl + Shift + D` otwiera okno wyboru MP4 lub MP3 dla zaznaczonego albo
odtwarzanego filmu. `Ctrl + P` otwiera menedżer, do którego można wkleić
adresy pojedynczych filmów, po jednym w wierszu, i dodać je do kolejki.
Nie jest to pobieranie całej playlisty jednym zadaniem. Domyślny folder
wynikowy to `Dokumenty\atube pobrane`; zmienisz go w `F4 → Pobieranie`.

W `F4 → Napisy` można włączyć odczytywanie bieżących napisów przez czytnik
ekranu. `Ctrl + Shift + W` otwiera ich historię. Menu pod lewym Altem zawiera
eksport pełnych napisów do TXT i DOCX. Pliki trafiają do podfolderu
`napisy export` w folderze pobierania.

## Audiodeskrypcja AI i prywatność

Podczas instalacji można wybrać dostawcę audiodeskrypcji albo odłożyć
konfigurację na później. Pierwsze uruchomienie pomaga wpisać klucz API;
jeśli masz już zapisaną konfigurację, zostaje ona zachowana.

W `F4 → Audiodeskrypcja` włącz opis tekstowy, wybierz dostawcę i wpisz
wymagane przez niego dane. W wersji 1.4.56 dostępne są:

- OpenAI
- Google Gemini
- Grok (xAI)
- Claude (Anthropic)
- Azure OpenAI
- Inny serwer zgodny z OpenAI (API Chat Completions lub Responses)

Wybrany model musi obsługiwać obrazy. Azure OpenAI wymaga adresu zasobu
i nazwy wdrożenia. Dla innego zgodnego serwera podaj adres API, model i format
API; klucz można zostawić pusty, jeśli serwer go nie wymaga. `Ctrl + D`
opisuje bieżącą scenę. Automatyczne opisy podczas odtwarzania wymagają
osobnego włączenia. Pobieranie MP4 z audiodeskrypcją tworzy także pliki SRT
i TXT. Przed taką operacją program pokazuje szacowaną liczbę zapytań; usługa
AI może naliczyć opłaty. Wybrany dostawca otrzymuje klatki obrazu potrzebne
do przygotowania opisu.

Ustawienia, logi i inne dane programu są przechowywane w
`%LOCALAPPDATA%\atube`. W `F4 → Google` można zaimportować tekstowy plik
cookies w formacie Netscape; ATube zapisuje zaszyfrowaną kopię dla bieżącego
konta Windows. Oryginalny plik eksportu pozostaje w miejscu wskazanym przez
użytkownika. Nie udostępniaj go w zgłoszeniach błędów.

## Pomoc i zgłoszenia

`F1` pokazuje pomoc w programie. Jeśli instalacja lub funkcja nie działa,
[otwórz zgłoszenie na GitHubie](https://github.com/sanklip98-sys/atube-download/issues).
Podaj wersję Windows i ATube, opis kroków oraz dokładny tekst błędu. Nie
dołączaj cookies ani kluczy API. Interfejs i część dokumentacji są po polsku;
angielskie tłumaczenie nie jest jeszcze kompletne.

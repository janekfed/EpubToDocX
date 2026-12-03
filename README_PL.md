# EpubToDocX

**[English version](README.md) | Polska wersja**

EpubToDocX to lekka aplikacja desktopowa dla systemu Windows, służąca do konwertowania ebooków EPUB na edytowalne dokumenty Microsoft Word DOCX z wykorzystaniem Pandoc.

Program powstał z myślą o prostym, wygodnym i dostępnym konwertowaniu książek elektronicznych. Łączy automatyczne wykrywanie i przygotowanie Pandoc, sekwencyjną konwersję wielu plików, obsługę przeciągania i upuszczania, dedykowany ciemny interfejs graficzny oraz automatyczne porządkowanie dokumentów wynikowych.

Wszystkie konwersje odbywają się lokalnie na komputerze użytkownika. Oryginalne pliki EPUB pozostają nienaruszone, istniejące dokumenty DOCX są zabezpieczone przed nadpisaniem, a logi diagnostyczne są przechowywane oddzielnie od gotowych dokumentów.

## Szybki start

1. Pobierz `EpubToDocX_v1.4_PL.zip` z sekcji [Releases](../../releases) i rozpakuj cały folder aplikacji.
2. Uruchom `Utwórz skrót z ikoną.cmd` z głównego folderu aplikacji. Program utworzy skrót `EpubToDocX` z dedykowaną ikoną w folderze aplikacji oraz na Pulpicie.
3. Przeciągnij jeden lub kilka plików EPUB na skrót `EpubToDocX`. Możesz również uruchomić skrót bez przekazywania plików, aby otworzyć standardowe okno wyboru dokumentów Windows.
4. W razie potrzeby zaznacz wiele plików EPUB jednocześnie. Program przetworzy je kolejno.
5. Śledź postęp w oknie graficznym. Po pomyślnym zakończeniu konwersji automatycznie otworzy się folder wynikowy, a aplikacja zostanie zamknięta.

## Okno aplikacji

![EpubToDocX – polski interfejs aplikacji](docs/screenshots/main-pl.png)

EpubToDocX wykorzystuje dedykowany interfejs graficzny Windows Forms w ciemnej stylistyce, spójnej z oprawą wizualną aplikacji AudDownloader.

Główne okno zawiera:

- **Nagłówek aplikacji** – wyświetla nazwę i wersję EpubToDocX.
- **Podtytuł** – informuje o funkcji konwersji EPUB do dokumentów Word.
- **Status** – pokazuje aktualnie wykonywaną operację lub nazwę przetwarzanego pliku.
- **Pasek postępu** – wizualizuje przygotowanie środowiska i postęp konwersji kolejnych dokumentów.
- **Dziennik aktywności** – prezentuje szczegółowe komunikaty operacyjne, sprawdzanie Pandoc, wyniki przetwarzania plików oraz informacje o błędach.

Interfejs wykorzystuje ciemne grafitowe tło, jasną typografię, niebieski wskaźnik postępu oraz osobne pole szczegółów.

Dziennik jest tylko do odczytu, obsługuje zawijanie tekstu i przewijanie pionowe oraz automatycznie przewija się do najnowszych komunikatów.

Pliki EPUB można również przeciągać bezpośrednio na otwarte okno aplikacji. Klawisz `Esc` zamyka program, jeśli konwersja nie jest aktualnie wykonywana. Podczas przetwarzania okno jest zabezpieczone przed przypadkowym zamknięciem.

## Pliki EPUB i DOCX

### Pliki wejściowe

Program obsługuje standardowe dokumenty z rozszerzeniem `.epub`.

Pliki można przekazać na dwa sposoby:

- **Przeciągnij i upuść:** Przeciągnij jeden lub kilka plików EPUB bezpośrednio na skrót aplikacji albo jej otwarte okno.
- **Okno wyboru plików:** Uruchom EpubToDocX bez przekazywania plików, aby otworzyć standardowe okno wyboru dokumentów Windows. Możesz zaznaczyć wiele plików podczas jednego wyboru.

Wszystkie wybrane dokumenty są przetwarzane kolejno, jeden po drugim.

### Nazewnictwo dokumentów wynikowych

Program zachowuje oryginalną nazwę pliku, zmieniając jedynie rozszerzenie z `.epub` na `.docx`.

Przykład:

```text
Przykładowa książka.epub
    ↓
Przykładowa książka.docx
```

Jeżeli dokument o takiej samej nazwie już istnieje, EpubToDocX automatycznie nada nowemu plikowi unikalną nazwę, zamiast nadpisywać istniejący dokument.

```text
Przykładowa książka.docx
Przykładowa książka (2).docx
Przykładowa książka (3).docx
```

Oryginalne pliki EPUB nigdy nie są modyfikowane ani usuwane.

## Silnik konwersji – Pandoc

EpubToDocX wykorzystuje [Pandoc](https://pandoc.org/) jako silnik konwersji dokumentów.

Pandoc bezpośrednio przekształca format EPUB w DOCX, wykorzystując mechanizm odczytu dokumentów EPUB i zapisu dokumentów Microsoft Word.

Konwersja odbywa się za pomocą następującego polecenia:

```powershell
pandoc --from=epub --to=docx --output="output.docx" "input.epub"
```

### Automatyczne wykrywanie i przygotowanie Pandoc

Nie jest wymagana osobna, ręczna instalacja Pandoc.

Przed rozpoczęciem konwersji EpubToDocX sprawdza dostępność pliku wykonywalnego Pandoc w następującej kolejności:

1. **Lokalna wersja przenośna:** Sprawdza folder `_Support/Pandoc` należący do aplikacji.
2. **Instalacja systemowa:** Sprawdza, czy Pandoc jest już dostępny w systemie poprzez zmienną środowiskową Windows PATH.
3. **Automatyczne pobranie:** Jeśli żadna z powyższych wersji nie jest dostępna, pobiera najnowsze oficjalne wydanie dla Windows z repozytorium Pandoc na GitHubie.

Jeśli pobranie jest konieczne, program:

- Pobiera informacje o wydaniu z oficjalnego API GitHub.
- Wyszukuje archiwum ZIP dla systemu Windows x86_64.
- Sprawdza, czy adres pobierania prowadzi do oficjalnego hosta GitHub.
- Zapisuje archiwum w folderze `Installers`.
- Weryfikuje sumę kontrolną SHA-256, jeśli wydanie udostępnia taką wartość.
- Rozpakowuje Pandoc do tymczasowego folderu.
- Wyszukuje plik `pandoc.exe` i przygotowuje lokalną wersję przenośną.
- Usuwa tymczasowy folder po pomyślnym przygotowaniu narzędzia.

Pobrane archiwum instalacyjne pozostaje zachowane do przyszłego wykorzystania. Rozpakowany plik Pandoc jest wykorzystywany podczas kolejnych konwersji, dzięki czemu nie ma potrzeby ponownego pobierania narzędzia.

## Folder wynikowy i organizacja plików

EpubToDocX automatycznie wykrywa rzeczywistą lokalizację systemowego folderu Pobrane w Windows, zamiast polegać wyłącznie na sztywno zdefiniowanej ścieżce profilu użytkownika.

Program wykorzystuje mechanizm Windows Known Folder, a w razie potrzeby stosuje dodatkowe metody wykrywania lokalizacji.

Wszystkie przekonwertowane dokumenty DOCX są zapisywane w:

```text
Pobrane/
└── EpubToDocX/
```

Aplikacja utrzymuje również osobny folder na pliki pomocnicze:

```text
Pobrane/
└── EpubToDocX/
    │
    ├── Przykładowa książka.docx
    ├── Kolejna książka.docx
    │
    └── _Support/
        │
        ├── Pandoc/
        │   └── Pliki przenośnej wersji Pandoc
        │
        ├── Installers/
        │   └── Pobrane archiwa ZIP Pandoc
        │
        └── Logs/
            └── Logi poszczególnych sesji konwersji
```

Taki podział pozwala oddzielić gotowe dokumenty od zależności aplikacji, pobranych pakietów instalacyjnych i informacji diagnostycznych.

## Przetwarzanie, weryfikacja i obsługa błędów

EpubToDocX wykorzystuje sekwencyjny proces konwersji, w którym każdy wybrany dokument jest indywidualnie sprawdzany.

Dla każdego pliku program:

1. Sprawdza, czy plik wejściowy istnieje.
2. Weryfikuje, czy ma rozszerzenie `.epub`.
3. Ustala dostępną nazwę pliku wynikowego.
4. Tworzy tymczasowy dokument DOCX.
5. Uruchamia proces konwersji Pandoc.
6. Sprawdza kod zakończenia Pandoc.
7. Weryfikuje, czy dokument wynikowy istnieje i nie jest pusty.
8. Przenosi zweryfikowany dokument do docelowej lokalizacji.

Jeśli konwersja pojedynczego pliku się nie powiedzie, program zgłasza błąd i kontynuuje przetwarzanie pozostałych wybranych dokumentów.

Po zakończeniu operacji wyświetlane jest podsumowanie zawierające liczbę poprawnie przekonwertowanych dokumentów oraz liczbę plików z błędami.

### Pomyślne zakończenie

Jeśli wszystkie wybrane pliki zostaną poprawnie przekonwertowane:

- Program potwierdza pomyślne zakończenie.
- Automatycznie otwiera folder wynikowy.
- Okno aplikacji zostaje zamknięte.

### Błędy konwersji

Jeśli jedna lub kilka konwersji zakończy się niepowodzeniem:

- Błąd zostaje zapisany w dzienniku operacji.
- Wyświetlane jest powiadomienie o błędzie.
- Okno aplikacji pozostaje otwarte.
- Folder wynikowy nie jest automatycznie otwierany.
- Tymczasowe pliki wynikowe nieudanych konwersji zostają usunięte.

Dzięki temu użytkownik może sprawdzić przyczynę problemu bez utraty informacji diagnostycznych.

## Logi diagnostyczne

Każda sesja konwersji generuje osobny plik diagnostyczny.

Logi są zapisywane w:

```text
Pobrane/EpubToDocX/_Support/Logs/
```

Zawierają zapis sesji PowerShell, w tym komunikaty operacyjne generowane podczas przygotowania środowiska, wykrywania i przygotowania Pandoc, konwersji poszczególnych plików, poprawnie wykonanych działań oraz zgłoszonych błędów.

Jeśli nie uda się uruchomić zapisu logu, program informuje o tym i kontynuuje konwersję.

## Konfiguracja i wymagania

EpubToDocX nie wymaga:

- Klucza API.
- Rejestracji konta.
- Zainstalowanego Microsoft Word.
- Korzystania z internetowych usług konwersji.
- Osobnej, ręcznej instalacji Pandoc.
- Pythona.

**Wymagania systemowe:**

- Windows 10 lub Windows 11.
- 64-bitowy system Windows (x64 lub ARM64) w przypadku automatycznego przygotowania Pandoc.
- Windows PowerShell 5.1.
- Dostęp do Internetu, jeśli Pandoc wymaga pobrania.

Program wykorzystuje Windows Forms do obsługi interfejsu graficznego oraz Pandoc do konwersji dokumentów.

## Prywatność i bezpieczeństwo plików

Wszystkie konwersje EPUB do DOCX odbywają się lokalnie na komputerze użytkownika.

Dokumenty EPUB nie są przesyłane do zewnętrznych stron internetowych ani usług konwersji.

Oryginalne pliki wejściowe pozostają nienaruszone, a istniejące dokumenty DOCX nie są nadpisywane.

Pandoc jest pobierany bezpośrednio z oficjalnego repozytorium wydań GitHub wyłącznie wtedy, gdy program nie znajdzie odpowiedniej wersji lokalnej lub systemowej.

## Zgłaszanie problemów

Jeśli napotkasz błąd, masz pytanie lub propozycję ulepszenia programu, skorzystaj z sekcji [Issues](../../issues) repozytorium.

Twoje uwagi pomagają rozwijać EpubToDocX i przygotowywać kolejne wersje aplikacji.

## ☕ Wsparcie

Jeśli EpubToDocX jest dla Ciebie przydatny, możesz wesprzeć jego rozwój, stawiając mi kawę!

[![Na kofeinę](https://img.buymeacoffee.com/button-api/?text=Na%20kofein%C4%99&slug=janfedorowicz&button_colour=46bfc8&font_colour=000000&font_family=Comic&outline_colour=000000&coffee_colour=FFDD00)](https://www.buymeacoffee.com/janfedorowicz)

# EpubToDocX

**[English version](README.md) | Polska wersja**

EpubToDocX to lekka aplikacja desktopowa dla systemu Windows, służąca do konwertowania ebooków EPUB na edytowalne dokumenty Microsoft Word DOCX z wykorzystaniem Pandoc.

Program powstał z myślą o prostym i wygodnym konwertowaniu książek elektronicznych. Łączy automatyczne przygotowanie niezbędnego narzędzia, przetwarzanie wielu plików, obsługę przeciągania i upuszczania, dedykowany ciemny interfejs graficzny oraz automatyczne porządkowanie dokumentów wynikowych.

Cały proces konwersji odbywa się lokalnie na komputerze użytkownika. Oryginalne pliki EPUB pozostają nienaruszone, istniejące dokumenty DOCX są zabezpieczone przed nadpisaniem, a logi diagnostyczne są przechowywane oddzielnie od gotowych dokumentów.

## Szybki start

1. Pobierz `EpubToDocX_v1.4_PL.zip` z sekcji [Releases](../../releases) i rozpakuj całe archiwum w wybranym folderze.
2. Uruchom `Utwórz skrót z ikoną.cmd` z głównego folderu aplikacji. Program utworzy skrót `EpubToDocX` z dedykowaną ikoną w folderze aplikacji oraz na Pulpicie. Plik konfiguracyjny skrótu zostanie automatycznie usunięty po pomyślnym wykonaniu zadania.
3. Przeciągnij jeden lub kilka plików EPUB na skrót `EpubToDocX`. Możesz również uruchomić skrót bez przekazywania plików, aby otworzyć standardowe okno wyboru dokumentów Windows.
4. W razie potrzeby zaznacz wiele plików EPUB jednocześnie. Program przetworzy je kolejno.
5. Po pomyślnym zakończeniu konwersji automatycznie otworzy się folder wynikowy, a aplikacja zostanie zamknięta.

## Okno aplikacji

EpubToDocX korzysta z dedykowanego interfejsu graficznego Windows Forms w ciemnej stylistyce, spójnej z oprawą wizualną aplikacji.

Główne okno zawiera:

- Nazwę i opis aplikacji.
- Informację o aktualnie wykonywanej operacji.
- Pasek postępu konwersji wielu plików.
- Bieżący dziennik operacji ze szczegółowymi komunikatami.
- Automatyczne przewijanie do najnowszych informacji.
- Komunikaty o błędach i szczegóły diagnostyczne.

Program wyświetla nazwę aktualnie przetwarzanego pliku oraz jego pozycję w kolejce. Pasek postępu aktualizuje się po zakończeniu konwersji kolejnych dokumentów.

Podczas pracy okno jest zabezpieczone przed przypadkowym zamknięciem. Po pomyślnym zakończeniu wszystkich konwersji aplikacja zamyka się automatycznie. Jeśli wystąpi błąd, okno pozostaje otwarte, umożliwiając sprawdzenie szczegółów.

## Pliki EPUB i DOCX

### Pliki wejściowe

Program obsługuje standardowe dokumenty z rozszerzeniem `.epub`.

Pliki można przekazać na dwa sposoby:

- **Przeciągnij i upuść:** Przeciągnij jeden lub kilka plików EPUB bezpośrednio na skrót aplikacji.
- **Okno wyboru plików:** Uruchom EpubToDocX bez przekazywania plików, aby otworzyć standardowe okno wyboru dokumentów Windows. Możesz zaznaczyć wiele plików podczas jednego wyboru.

Pliki można również przeciągać bezpośrednio na otwarte okno graficzne aplikacji.

Wszystkie wybrane dokumenty są przetwarzane kolejno, jeden po drugim, w otrzymanej kolejności.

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

Pandoc bezpośrednio przekształca format EPUB w DOCX, wykorzystując mechanizm odczytu dokumentów EPUB i zapisu dokumentów Word.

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

Pobrane archiwum instalacyjne pozostaje zachowane do przyszłego wykorzystania. Rozpakowany plik Pandoc jest wykorzystywany podczas kolejnych konwersji, dzięki czemu nie ma potrzeby ponownego pobierania narzędzia, o ile jego lokalna kopia pozostaje dostępna.

## Folder wynikowy i organizacja plików

EpubToDocX automatycznie wykrywa rzeczywistą lokalizację systemowego folderu Pobrane w Windows, zamiast korzystać ze sztywno zdefiniowanej ścieżki profilu użytkownika.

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

Dzięki temu użytkownik może sprawdzić przyczynę problemu bez utraty informacji diagnostycznych wyświetlanych przez program.

## Logi diagnostyczne

Każda sesja konwersji generuje osobny plik diagnostyczny.

Logi są zapisywane w:

```text
Pobrane/EpubToDocX/_Support/Logs/
```

Zawierają zapis sesji PowerShell, w tym komunikaty operacyjne generowane podczas konwersji, przygotowania Pandoc, poprawnie wykonanych działań oraz zgłoszonych błędów.

Jeśli nie uda się uruchomić zapisu logu, program informuje o tym i kontynuuje konwersję.

## Konfiguracja i wymagania

EpubToDocX nie wymaga:

- Klucza API.
- Rejestracji konta.
- Zainstalowanego Microsoft Word.
- Korzystania z internetowych usług konwersji.
- Osobnej, ręcznej instalacji Pandoc.

**Wymagania systemowe:**

- Windows 10 lub Windows 11.
- 64-bitowy system Windows w przypadku automatycznego przygotowania Pandoc.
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

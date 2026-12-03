# EpubToDocX

**[English version](README.md) | Polska wersja**

EpubToDocX to niewielka aplikacja desktopowa dla systemu Windows, służąca do konwertowania książek elektronicznych EPUB na edytowalne dokumenty Microsoft Word w formacie DOCX.

Program powstał z myślą o maksymalnie prostym i wygodnym przetwarzaniu ebooków. Obsługuje konwersję wielu plików, przeciąganie i upuszczanie, automatyczne przygotowanie Pandoc oraz dedykowany interfejs graficzny.

Wszystkie pliki są przetwarzane lokalnie. Oryginalne dokumenty EPUB pozostają nienaruszone, istniejące pliki DOCX nie są nadpisywane, a gotowe dokumenty i pliki pomocnicze są automatycznie porządkowane w odpowiednich folderach.

## Szybki start

1. Pobierz `EpubToDocX_v1.4_PL.zip` z sekcji [Releases](../../releases) i rozpakuj całe archiwum w wybranym miejscu.
2. Uruchom `Utwórz skrót z ikoną.cmd`. Program utworzy skrót `EpubToDocX` w folderze aplikacji oraz na Pulpicie.
3. Przeciągnij jeden lub kilka plików EPUB na skrót albo uruchom program i wybierz dokumenty w oknie dialogowym.
4. Aplikacja otworzy ciemne okno graficzne i rozpocznie konwersję wybranych plików, kolejno jeden po drugim.
5. Po pomyślnym przekonwertowaniu wszystkich dokumentów automatycznie otworzy się folder wynikowy, a aplikacja zostanie zamknięta.

## Okno aplikacji

EpubToDocX korzysta z dedykowanego interfejsu graficznego Windows Forms w ciemnej stylistyce, zapewniającego czytelne informacje podczas konwersji.

Okno zawiera:

- Nazwę i opis aplikacji.
- Informację o aktualnie wykonywanej operacji.
- Pasek postępu konwersji.
- Dziennik operacji z komunikatami i szczegółami diagnostycznymi.
- Automatyczne przewijanie do najnowszych komunikatów.
- Informacje o błędach, jeśli konwersja się nie powiedzie.

Interfejs pokazuje aktualnie przetwarzany plik i aktualizuje pasek postępu po zakończeniu konwersji kolejnych dokumentów.

Podczas pracy aplikacja zabezpiecza okno przed przypadkowym zamknięciem. Po pomyślnym zakończeniu konwersji zamyka się automatycznie. Jeśli wystąpi błąd, okno pozostaje otwarte, umożliwiając sprawdzenie szczegółów.

## Sposób działania

### Wybór plików wejściowych

Program obsługuje dwa sposoby przekazywania dokumentów:

- **Przeciągnij i upuść:** Przeciągnij jeden lub kilka plików EPUB bezpośrednio na skrót EpubToDocX.
- **Okno wyboru plików:** Uruchom aplikację bez przekazywania plików, aby otworzyć standardowe okno wyboru dokumentów Windows. Można w nim zaznaczyć wiele plików jednocześnie.

Wybrane dokumenty są przetwarzane kolejno, jeden po drugim.

### Konwersja EPUB do DOCX

EpubToDocX wykorzystuje **Pandoc** jako silnik konwersji dokumentów.

Dla każdego wybranego pliku program:

1. Sprawdza, czy plik wejściowy istnieje i ma rozszerzenie EPUB.
2. Ustala unikalną nazwę dokumentu wynikowego.
3. Konwertuje dokument EPUB do formatu DOCX za pomocą Pandoc.
4. Sprawdza kod zakończenia procesu konwersji.
5. Weryfikuje, czy dokument wynikowy istnieje i nie jest pusty.
6. Przenosi zweryfikowany dokument tymczasowy do docelowej lokalizacji.

Gotowy dokument DOCX zachowuje oryginalną nazwę pliku EPUB, o ile nie istnieje już dokument o takiej nazwie.

### Zabezpieczenie plików wynikowych

Istniejące dokumenty DOCX nigdy nie są nadpisywane.

Jeśli w folderze wynikowym znajduje się już plik o takiej samej nazwie, program automatycznie nadaje nowemu dokumentowi unikalną nazwę, dodając kolejny numer.

Przykład:

```text
Przykładowa książka.epub
    ↓
Przykładowa książka.docx
Przykładowa książka (2).docx
Przykładowa książka (3).docx
```

Oryginalne pliki EPUB pozostają bez zmian.

## Automatyczna konfiguracja Pandoc

Pandoc jest silnikiem konwersji odpowiedzialnym za przekształcanie plików EPUB w dokumenty DOCX.

Przed rozpoczęciem pracy EpubToDocX automatycznie sprawdza dostępność Pandoc.

Proces wykrywania i przygotowania narzędzia przebiega w następującej kolejności:

1. Program sprawdza, czy przenośna wersja Pandoc znajduje się w folderze pomocniczym aplikacji.
2. Jeśli jej nie ma, sprawdza, czy Pandoc jest już zainstalowany w systemie i dostępny poprzez zmienną środowiskową Windows PATH.
3. Jeśli żadna wersja nie jest dostępna, pobiera najnowsze oficjalne wydanie Pandoc z repozytorium GitHub.
4. Pobiera oficjalne archiwum dla systemu Windows.
5. Weryfikuje sumę kontrolną SHA-256, jeśli wydanie udostępnia taką wartość.
6. Rozpakowuje Pandoc do folderu pomocniczego aplikacji.
7. Wykorzystuje przygotowany plik wykonywalny do konwersji.

Nie jest wymagana osobna instalacja Pandoc ani ręczna konfiguracja.

Pobrane archiwum pozostaje w folderze Installers, natomiast rozpakowane narzędzie jest przechowywane oddzielnie i może być wykorzystywane przy kolejnych uruchomieniach.

Automatyczne przygotowanie Pandoc obsługuje systemy Windows x64 i ARM64.

## Folder wynikowy i organizacja plików

Wszystkie przekonwertowane dokumenty są automatycznie zapisywane w dedykowanym folderze `EpubToDocX`, znajdującym się w systemowym folderze Pobrane.

Program samodzielnie wykrywa rzeczywistą lokalizację folderu Pobrane w Windows, zamiast zakładać jego standardową ścieżkę.

Struktura katalogów wygląda następująco:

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
        │   └── Pobrane archiwa Pandoc
        │
        └── Logs/
            └── Logi poszczególnych sesji konwersji
```

Folder `_Support` oddziela pliki pomocnicze aplikacji od gotowych dokumentów.

### Logi diagnostyczne

Każda sesja konwersji generuje osobny plik diagnostyczny.

Logi zawierają informacje o przebiegu operacji, wybranych plikach, dostępności i przygotowaniu Pandoc, poprawnie wykonanych działaniach oraz ewentualnych błędach.

Wszystkie logi są zapisywane w `_Support/Logs` i mogą być wykorzystane do diagnozowania problemów.

## Obsługa błędów i zabezpieczenia

EpubToDocX wykorzystuje kilka mechanizmów walidacji i obsługi błędów.

- Brakujące lub nieprawidłowe pliki wejściowe są zgłaszane.
- Pliki z nieobsługiwanym rozszerzeniem są odrzucane.
- Błędy pobierania Pandoc i rozpakowywania archiwum są raportowane.
- Niepowodzenie weryfikacji SHA-256 uniemożliwia wykorzystanie nieweryfikowanego archiwum.
- Brak dokumentu wynikowego lub pusty dokument są traktowane jako błędy konwersji.
- Istniejące dokumenty DOCX są zabezpieczone przed przypadkowym nadpisaniem.
- Pliki tymczasowe są usuwane, jeśli konwersja się nie powiedzie.

Błąd dotyczący pojedynczego dokumentu nie przerywa próby konwersji pozostałych wybranych plików.

Po zakończeniu pracy aplikacja wyświetla podsumowanie zawierające liczbę poprawnie przekonwertowanych dokumentów oraz liczbę plików, przy których wystąpiły błędy.

Jeśli choć jedna konwersja zakończy się niepowodzeniem, folder wynikowy nie zostanie automatycznie otwarty, a okno aplikacji pozostanie dostępne w celu sprawdzenia szczegółów.

## Konfiguracja, historia i wymagania

EpubToDocX nie wymaga klucza API, rejestracji konta ani korzystania z zewnętrznych usług konwersji.

**Wymagania:**

- Windows 10 lub Windows 11.
- Windows PowerShell 5.1.
- Windows x64 lub ARM64 w przypadku automatycznego przygotowania Pandoc.
- Dostęp do Internetu, jeśli Pandoc wymaga pobrania.

Instalacja Microsoft Word nie jest wymagana.

Sama konwersja odbywa się lokalnie za pomocą Pandoc. Pliki EPUB nie są przesyłane do internetowych usług konwersji.

## Uwagi dotyczące konwersji

EPUB i DOCX to różne formaty dokumentów. Pandoc automatycznie przekształca zawartość, jednak bardziej złożone układy książek mogą wymagać dodatkowych korekt formatowania w Wordzie.

EpubToDocX koncentruje się na niezawodnej konwersji wielu plików, prostej obsłudze, bezpiecznym zarządzaniu dokumentami i utrzymaniu porządku w folderze wynikowym.

## Zgłaszanie problemów

Jeśli napotkasz problem lub masz propozycję ulepszenia programu, zgłoś ją w sekcji [Issues](../../issues) repozytorium.

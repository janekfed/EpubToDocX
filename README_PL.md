# EpubToDocX

[English version](README.md) · [Wersja polska](README_PL.md)

**Od EPUB do edytowalnego dokumentu Word.**

EpubToDocX to lekkie narzędzie dla systemu Windows, które konwertuje
książki EPUB do plików DOCX. Możesz wybrać jedną książkę lub przekonwertować
kilka w jednej sesji. Gotowe dokumenty możesz edytować w Wordzie lub
innym edytorze obsługującym DOCX.

[Pobierz EpubToDocX](https://github.com/janekfed/EpubToDocX/releases/latest)

## Szybki start

1. Pobierz archiwum ZIP dla Windows z sekcji **Assets** i rozpakuj je w całości.
2. Otwórz rozpakowany folder `EpubConverter`.
3. Uruchom `EpubToDocX-PL.exe`, aby korzystać z wersji polskiej, lub
   `EpubToDocX-EN.exe`, aby korzystać z wersji angielskiej. Folder
   `EpubToDocX_Data` zostaw obok plików EXE.
4. Wybierz jeden lub kilka plików EPUB. Możesz też przeciągnąć je
   bezpośrednio na wybrany plik EXE.

Gotowe dokumenty znajdziesz w `Pobrane\EpubToDocX`. Jeśli folder Pobrane
został przeniesiony lub przekierowany, program użyje jego aktualnej lokalizacji.

## Najważniejsze funkcje

- Konwersja wielu plików EPUB po kolei.
- Wybór plików w oknie lub przeciąganie ich na plik EXE.
- Automatyczne wykrywanie folderu Pobrane w systemie Windows.
- Ochrona istniejących plików DOCX przez dodanie numeru, gdy nazwa jest już zajęta.
- Informacje o postępie konwersji i podsumowanie ewentualnych błędów.
- Polska i angielska wersja programu.

## Jak działa program

EpubToDocX korzysta z Pandoc i najpierw szuka go na komputerze. Jeśli go
nie znajdzie, pobiera przenośną wersję z oficjalnego repozytorium Pandoc
i zapisuje ją w `Pobrane\EpubToDocX\_Support` na potrzeby kolejnych uruchomień.

Jeśli wszystkie pliki zostaną poprawnie przekonwertowane, EpubToDocX
otwiera folder wynikowy i zamyka się. Gdy konwersja któregoś pliku się
nie powiedzie, program przetwarza pozostałe pliki. Na końcu pokazuje
szczegóły błędów i czeka na naciśnięcie klawisza Enter przed zamknięciem.

## Prywatność i jakość konwersji

Konwersja odbywa się na Twoim komputerze. Program korzysta z internetu,
jeśli musi pobrać Pandoc. Twoje pliki EPUB pozostają na komputerze.

Wynikowy DOCX jest przeznaczony do edycji. Złożony układ książki EPUB może
wymagać ręcznych poprawek po konwersji.

## Wymagania

- Windows 10 lub Windows 11, 64-bit.
- Windows PowerShell 5.1.
- Dostęp do internetu, jeśli trzeba pobrać Pandoc.

## Oprogramowanie zewnętrzne

- [Pandoc](https://github.com/jgm/pandoc) odpowiada za konwersję dokumentów.
- ExeFoundry służy do tworzenia polskiego i angielskiego pliku EXE.
  Jego licencja oraz informacje o oprogramowaniu zewnętrznym znajdują się
  w folderze `EpubToDocX_Data`.

## Zgłaszanie problemów

Jeśli konwersja się nie powiedzie, podaj wersję Windows, wersję EpubToDocX
i treść błędu w [zgłoszeniu na GitHubie](https://github.com/janekfed/EpubToDocX/issues).

---

## Wsparcie

Jeśli EpubToDocX jest dla Ciebie przydatny, możesz wesprzeć jego rozwój, stawiając mi kawę!

[![Na kofeinę](https://img.buymeacoffee.com/button-api/?text=Na%20kofein%C4%99&slug=janfedorowicz&button_colour=46bfc8&font_colour=000000&font_family=Comic&outline_colour=000000&coffee_colour=FFDD00)](https://www.buymeacoffee.com/janfedorowicz)

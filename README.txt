Centrum Szkoleń 0.4 — wersja testowa

Instalacja: PRZED PODMIANĄ wyeksportuj kopię JSON w działającej aplikacji 0.3. Następnie prześlij wszystkie 6 plików z archiwum do katalogu GitHub Pages i odśwież stronę. Jeśli iPhone nadal pokazuje 0.3, zamknij kartę i otwórz ponownie po publikacji.

Dane: zachowano klucz localStorage firstaid-pwa-v01 i format eksportu firstaid-pwa-v01. Nie usuwaj danych przeglądarki. Stare rekordy modułów pozostają; dla sprzętu ze zdefiniowanym nowym przelicznikiem pierwszeństwo ma przelicznik magazynowy, a dla innych stary sposób liczenia.

Funkcje: typy Szkolenie/Event/Targi, szablony z modułami, kopiowanie modułów, kolejność modułów, przeliczniki w magazynie, dodatkowe wyposażenie konkretnego wydarzenia, rezerwacje materiałów potwierdzonych wydarzeń, kolizje sprzętu wielokrotnego użytku, zapamiętywane zaznaczenia pakowania.

Uwaga: wersja testowa, nieprzetestowana na iOS Safari. Zakończenie wydarzenia odejmuje zużywalne pozycje od stanu magazynu tylko raz; gdy zużycie przekracza stan, magazyn nie schodzi poniżej zera — nadwyżka nie jest osobno księgowana. Ręczne korekty i zwroty zużycia nie są zaimplementowane. Zmiany przeliczników mogą przeliczyć planowane wydarzenia; zakończone mają zapisane zapotrzebowanie.

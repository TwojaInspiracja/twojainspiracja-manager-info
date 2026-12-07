# TwojaInspiracja Manager PRO

## 1. Informacje o aplikacji

TwojaInspiracja Manager PRO to lokalna aplikacja komputerowa przeznaczona do zarządzania ofertami sprzedażowymi Allegro na potrzeby własnej firmy.

Aplikacja wykorzystuje oficjalne Allegro REST API w celu usprawnienia codziennej obsługi ofert oraz ograniczenia konieczności ręcznego wprowadzania powtarzalnych zmian.

## 2. Planowane funkcjonalności

- Pobieranie listy ofert Allegro.
- Wyszukiwanie i filtrowanie ofert.
- Hurtowa edycja tytułów.
- Hurtowa edycja opisów z zachowaniem indywidualnych zdjęć.
- Edycja parametrów produktów i ofert w zakresie dozwolonym przez API.
- Edycja cen oraz deklarowanego czasu wysyłki.
- Kontrola długości i poprawności tytułów.
- Podgląd zmian przed ich zatwierdzeniem.
- Tworzenie lokalnych kopii zapasowych.
- Historia wykonanych operacji.
- Przywracanie poprzednich danych, jeśli pozwala na to API.
- Eksport danych ofert do plików CSV.

## 3. Technologia

- System operacyjny: Windows.
- Język programowania: Python.
- Interfejs graficzny: PySide6 (Qt).
- Lokalna baza danych: SQLite.
- Integracja: Allegro REST API.
- Komunikacja: HTTPS.
- Autoryzacja: OAuth 2.0 Authorization Code Flow.

## 4. Autoryzacja

Użytkownik rozpoczyna autoryzację z poziomu aplikacji. Logowanie odbywa się w przeglądarce internetowej na oficjalnej stronie Allegro.

Po zaakceptowaniu wymaganych uprawnień użytkownik zostaje przekierowany do lokalnej aplikacji.

Aplikacja nie pobiera ani nie przechowuje hasła użytkownika do Allegro.

Planowany adres przekierowania:

`http://localhost:8000`

## 5. Wymagane uprawnienia API

| Scope | Zastosowanie |
|---|---|
| `allegro:api:sale:offers:read` | Pobieranie ofert, opisów, cen i parametrów produktów. |
| `allegro:api:sale:offers:write` | Aktualizacja tytułów, opisów, cen, parametrów i pozostałych obsługiwanych danych ofert. |

Aplikacja nie wymaga dostępu do zamówień, płatności, finansów, wiadomości ani danych osobowych kupujących.

## 6. Wykorzystywane zasoby API

Planowane zasoby:

- GET /sale/offers
- GET /sale/product-offers/{offerId}
- PATCH /sale/product-offers/{offerId}
- GET /sale/categories
- GET /sale/categories/{categoryId}/parameters

Zakres wykorzystywanych metod będzie dostosowywany do aktualnej dokumentacji Allegro REST API.

## 7. Bezpieczeństwo danych

Planowane zabezpieczenia:

- Bezpieczne lokalne przechowywanie tokenów OAuth.
- Szyfrowana komunikacja z Allegro.
- Brak przesyłania danych ofert na zewnętrzne serwery aplikacji.
- Oddzielenie danych i autoryzacji poszczególnych kont.
- Kopie zapasowe danych przed wykonaniem operacji zbiorczych.
- Podgląd i ręczne zatwierdzanie zmian.
- Obsługa błędów oraz limitów zapytań API.
- Możliwość odłączenia konta Allegro.

Aplikacja będzie respektować ograniczenia katalogu produktów oraz aktualny regulamin Allegro REST API.

## 8. Identyfikacja aplikacji

Aplikacja będzie przekazywać własny nagłówek HTTP User-Agent, zawierający nazwę zarejestrowanej aplikacji, aktualną wersję oprogramowania oraz adres niniejszej dokumentacji.

## 9. Status projektu

Aplikacja znajduje się w fazie projektowania i rozwoju.

Pierwsza wersja będzie umożliwiała pobieranie ofert w trybie odczytu. Funkcje edycji zostaną udostępnione po przeprowadzeniu testów.

Aplikacja jest przeznaczona do użytku wewnętrznego firmy. Konta należące do innych podmiotów nie będą autoryzowane w ramach prywatnego klucza API.

## 10. Kontakt

Administrator: TwojaInspiracja

Adres e-mail: twoja.inspiracja2017@gmail.com

Dokumentacja:
https://github.com/TwojaInspiracja/twojainspiracja-manager-info

## 11. Dokumentacja Allegro REST API

https://developer.allegro.pl/

https://developer.allegro.pl/documentation/

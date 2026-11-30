# Navilo — instrukcje dla agentów

Navilo to webowa nawigacja wewnątrz szpitala: pacjent skanuje QR, wybiera cel i dostaje instrukcje dojścia z pomocniczą mapą. Autorka utrzymuje dane w minimalnym edytorze i publikuje je jako niezmienne rewizje.

## Dokumenty — czytaj przed pracą

- [PRD](docs/superpowers/specs/2026-10-29-navilo-design.md) — wymagania produktu i ustalenia autorki.
- [Projekt techniczny](docs/superpowers/specs/2026-10-29-navilo-technical-design.md) — architektura, kontrakt danych, bezpieczeństwo (rozdz. 14), poziomy w obrębie piętra (rozdz. 15), dostępność (rozdz. 16), konwencje (rozdz. 17).
- [Plan implementacji](docs/superpowers/plans/2026-10-29-navilo-pilot.md) — zadania 1–12, ograniczenia globalne, sposób pracy oraz tabela „Zależności i wykonawcy zadań”. Realizuj tylko zadanie, które zostało Ci przydzielone, i tylko gdy zadania, od których zależy, mają zmergowane PR.

Gdy te dokumenty są sprzeczne z tym plikiem, obowiązują dokumenty; zgłoś sprzeczność autorce. Nie rozpoczynaj implementacji, dopóki ostatni akapit planu stwierdza, że zmiany czekają na akceptację autorki.

## Kto wykonuje zadania

- Zadanie 1 (projekt UI) to rozmowa projektowa z autorką; bez jej akceptacji projektu nie powstają ekrany (zadania 5–10; w zadaniu 5 dotyczy to ekranu logowania).
- Zadania 2 i 11 obejmują ustawienia kont autorki (GitHub, Railway, DNS w OVH, sekrety): przygotowujesz pliki i polecenia, a wykonujesz je dopiero po potwierdzeniu autorki w bieżącej sesji.
- Zadanie 12 i punkt decyzyjny po zadaniu 7 wykonuje autorka; agent pomaga.

## Zasady bezwzględne

1. **Anonimowość szpitala.** Repozytorium jest publiczne. W kodzie, dokumentacji, danych testowych, fixture, komunikatach commitów, opisach PR i issue nie może być niczego, co pozwala zidentyfikować szpital: nazwy szpitala ani miejscowości, oznaczeń budynków i bloków, rzędnych ani wymiarów z planów, konkretnych nazw oddziałów i poradni. Używaj nazw ogólnych („Oddział A”, „Poradnia specjalistyczna”).
2. **Plany źródłowe nigdy nie trafiają do gita.** Pliki planów technicznych szpitala leżą lokalnie w katalogu głównym repozytorium; `.gitignore` wyklucza pliki PDF, DWG i DXF w całym repozytorium. Jeśli kiedyś potrzebny będzie publiczny PDF, wymaga to decyzji autorki i jawnego wyjątku. Nie dodawaj ich do commitów, nie kopiuj, nie cytuj ich nazw ani treści w plikach repozytorium. Przed każdym commitem sprawdź `git status`.
3. **Brak sekretów w repozytorium.** Hasła, klucze i connection stringi tylko w sekretach środowiska (lokalnie user-secrets lub zmienne środowiskowe, produkcyjnie Railway).
4. **Nie zmieniaj konfiguracji gita.** Repozytorium ma lokalnie ustawiony adres e-mail no-reply GitHub; nie nadpisuj `user.email`.
5. **Nie wykonuj merge ani push na `main`.** Merge wykonuje autorka i to on jest jej akceptacją; PR nie wymaga zatwierdzenia (Approve), bo PR otwierane z konta autorki nie mogą być przez nią zatwierdzone.

## Proces zmian

- Gałąź `task/NN-short-name` z aktualnego `main`; PR do `main` z tytułem w Conventional Commits po angielsku i `Closes #<issue>`.
- Przed PR: zielone testy lokalnie, a w opisie PR sekcja „Security audit” z wynikiem `/security-review` na diffie i checklistą (uwierzytelnienie i autoryzacja, izolacja organizacji, walidacja wejścia, ujawnianie danych, sekrety, nagłówki i CSP, limity, zależności, anonimowość szpitala). Dla zmian UI także sekcja „Accessibility”.
- Znaleziska wysokie i krytyczne naprawiasz przed PR albo zgłaszasz autorce do decyzji.
- TDD: najpierw test, potwierdzenie RED, implementacja, GREEN — tak jak opisują kroki planu.

## Konwencje

- Kod, identyfikatory, nazwy testów, commity, PR i logi — po angielsku. Komentarze tylko niezbędne, po angielsku. Dokumentacja projektu po polsku. Teksty interfejsu wyłącznie w plikach tłumaczeń (i18next).
- Baza PostgreSQL: nazwy tabel, kolumn, kluczy i indeksów w snake_case; C# w PascalCase, JSON API w camelCase.
- Stack: .NET 11 (SDK 11.0.100 przypięty w `global.json`), ASP.NET Core 11, EF Core 11, Npgsql EF Core 11, PostgreSQL ≥ 16, React + TypeScript strict + Vite, Node.js 24 LTS, npm workspaces. Wersje pakietów przypięte w lockfile.
- Identyfikatory UUID v7, chwile w UTC (`DateTimeOffset`, `timestamptz`), zegar przez `TimeProvider`.

## Reguły techniczne łatwe do przeoczenia

- Każda nowa reguła walidacji grafu lub pakietu wymaga przypadku w `testdata/conformance/invalid/` (zakres `package` albo `graph`, ścieżka błędu jako JSON Pointer); kody błędów są wspólne dla .NET i TypeScript.
- Graf jest zapisywany w kolumnie jsonb jako string z jawną serializacją System.Text.Json; bez mapowania `ToJson`/owned types w EF Core.
- Dane z grafu (nazwy, opisy, wskazówki) wyświetlamy wyłącznie jako tekst, nigdy jako HTML.
- Bez zewnętrznych CDN, fontów i skryptów — bez wyjątków; jedna polityka CSP dla całej aplikacji. Bez CAPTCHY.
- Ścieżka pacjenta nie wywołuje Identity ani `/api/auth/*`.
- Logowanie dwuskładnikowe (TOTP) administratorów jest wymagane we wszystkich środowiskach poza Development; nie dodawaj obejść ani flag wyłączających je w innych środowiskach. Adres IP klienta wyznacza wyłącznie ClientIpResolver.
- Panel nie usuwa rekordów biznesowych (soft delete odłożony); marker QR wyłącza się przez `IsActive`.
- Polecenia operatora wczytują hasła z wejścia, nigdy z argumentów wiersza poleceń.

## Kiedy zatrzymać się i zapytać autorkę

- EFCore.NamingConventions nie ma wersji zgodnej z EF Core 11 albo nie działa poprawnie (również dla tabel Identity i Data Protection) — nie wprowadzaj własnej konwencji bez decyzji.
- Wymaganie z dokumentów jest niejasne lub sprzeczne, a zły wybór zmieniłby kontrakt danych, bezpieczeństwo lub zakres.
- Zadanie wymaga zakupu, nowej usługi, zmiany ustawień GitHub, Railway lub OVH albo działania na koncie autorki. Cloudflare nie jest częścią pilotażu; jego wdrożenie wymaga decyzji autorki.
- Zadania z ekranami (5–10) wymagają zatwierdzonego projektu UI z zadania 1; bez niego nie projektuj UI samodzielnie.

## Środowisko lokalne

Windows; dostępne PowerShell i Git Bash, Docker, .NET 11 SDK, Node.js 24, GitHub CLI (zalogowane konto autorki). PostgreSQL lokalnie przez `docker compose up -d`. Zbiorcza weryfikacja (po utworzeniu narzędzi w zadaniu 3): `dotnet test Navilo.slnx`, `npm run check`, `npm run test:unit`, `npm run build`, `npm run test:e2e`.

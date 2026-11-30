# Navilo Pilot Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Uruchomić webową nawigację pilotażowego budynku z minimalnym edytorem, QR i trzema wariantami tras, z interfejsem zaprojektowanym przed implementacją i z bezpieczeństwem wbudowanym w proces od pierwszego zadania.

**Architecture:** Jedna aplikacja ASP.NET Core udostępnia API i frontend React. Dane robocze są zapisywane w PostgreSQL, publikacja tworzy niezmienne rewizje. Silnik TypeScript jest współdzielony przez podgląd edytora i aplikację pacjenta.

**Tech Stack:** .NET 11 (SDK 11.0.100), ASP.NET Core 11, EF Core 11, Npgsql EF Core 11, PostgreSQL ≥ 16, React, TypeScript strict, Vite, Leaflet 1.9.4, i18next, Vitest, xUnit, Playwright z axe-core, Docker, GitHub Actions, GitHub Projects, Railway. Szczegóły w projekcie technicznym.

**Spec:** [PRD](../specs/2026-10-29-navilo-design.md), [projekt techniczny](../specs/2026-10-29-navilo-technical-design.md).

Status: zaakceptowany przez użytkowniczkę 29 października 2026 r.; zaktualizowany i ponownie zaakceptowany 30 listopada 2026 r. po uwagach i decyzjach użytkowniczki (publiczne repozytorium, krawędzie steps/ramp, posiadana domena, projekt UI na początku, CI i GitHub Projects od startu, audyt bezpieczeństwa przed każdym PR, dostępność dla osób niedowidzących, .NET 11, snake_case, kod po angielsku, nieaktualny terminarz). Implementacja nie została rozpoczęta. Zadania 1–12 mają zależności opisane w każdym zadaniu; nie są instrukcją uruchomienia wszystkich zadań równolegle.

## Global Constraints

- **Terminarz:** daty z wcześniejszych wersji dokumentów są nieaktualne. Obowiązuje kolejność zadań; nowy termin uruchomienia pilotażu zostanie ustalony przez autorkę.
- Zakres pilotażu: siedem kondygnacji wskazanego skrzydła według PRD; dokładny zakres budynku potwierdzamy po otrzymaniu kompletu planów (obecnie dostępne są plany parteru kilku bloków).
- Budżet pracy autorki: około 6 godzin tygodniowo, ze wsparciem agentów AI.
- Budżet na utrzymanie podczas pilotażu: 100 zł miesięcznie.
- Pacjent nie zakłada konta i nie loguje się.
- Typowy użytkownik (ustalenie użytkowniczki): rodzic z dzieckiem, zestresowany, raczej z dzieckiem w nosidełku niż z wózkiem.
- Warianty tras: optymalny (domyślny), bez windy oraz bez schodów.
- Domyślnym językiem jest polski; pilotaż może być wyłącznie po polsku, projekt od początku przygotowany do tłumaczeń (kolejno en, ru, uk).
- **Backend:** .NET 11, ASP.NET Core 11, EF Core 11 i Npgsql EF Core 11 (wymaga PostgreSQL ≥ 16). .NET 11 jest wydaniem STS ze wsparciem do listopada 2028 r.
- **Nazewnictwo bazy:** tabele, kolumny, klucze, indeksy i ograniczenia w snake_case, również dla tabel Identity i Data Protection. JSON API pozostaje w camelCase.
- **Anonimowość szpitala (decyzja autorki z 30 listopada 2026 r.):** repozytorium jest publiczne, więc nic w kodzie, dokumentacji, danych testowych, opisach PR, issue, komunikatach commitów ani historii nie może pozwolić jednoznacznie zidentyfikować szpitala: bez nazwy szpitala i miejscowości, bez oznaczeń budynków i bloków, rzędnych i wymiarów z planów, a nazwy oddziałów i poradni wyłącznie ogólne (np. „Oddział A”, „Poradnia specjalistyczna”). Rzeczywiste dane szpitala istnieją tylko w bazie produkcyjnej i w prywatnych notatkach autorki poza repozytorium.
- **Język kodu:** cały kod, identyfikatory, nazwy testów, komunikaty commitów, tytuły PR i komunikaty logów po angielsku. Komentarze tylko tam, gdzie są niezbędne, po angielsku. Dokumentacja projektu pozostaje po polsku; teksty interfejsu wyłącznie w plikach tłumaczeń.
- **Proces zmian:** każda zmiana trafia do `main` wyłącznie przez PR z gałęzi zadania. Przed merge wymagane są: zielone CI (testy, build, skany bezpieczeństwa) oraz audyt bezpieczeństwa opisany w PR. Merge wykonuje autorka po akceptacji.
- **Bezpieczeństwo:** maksymalna ochrona przed botami i włamaniami zgodnie z rozdziałem 14 projektu technicznego (ochrona DDoS Railway, rate limiting i lockout w aplikacji, logowanie dwuskładnikowe administratorów wymagane poza środowiskiem deweloperskim, nagłówki bezpieczeństwa, CSP bez wyjątków, skany zależności, sekretów, kodu i obrazu; Cloudflare jako procedura awaryjna, nie w pilotażu).
- **CI:** GitHub Actions od zadania 2; każde kolejne zadanie rozszerza pipeline o własne testy.
- **Śledzenie projektu:** GitHub Projects; każde zadanie planu jest issue w projekcie, PR zamyka swoje issue.
- **Dostępność:** WCAG 2.2 AA jako minimum dla całej aplikacji; dla ścieżki pacjenta dodatkowo kontrast tekstu instrukcji co najmniej 7:1, poprawne działanie przy powiększeniu tekstu do 200% i systemowym dużym rozmiarze czcionki, pełna obsługa czytników ekranu (VoiceOver, TalkBack) oraz brak informacji przekazywanej wyłącznie kolorem lub wyłącznie mapą. Automatyczne testy axe-core w CI.
- Hosting: Railway; uwierzytelnianie: ASP.NET Core Identity; publiczna rejestracja wyłączona.
- Identyfikatory biznesowe: UUID v7; Guid w .NET i uuid dla relacyjnych PK/FK PostgreSQL, string w API/TypeScript i osadzonym JSONB. Identity używa kluczy Guid; techniczne klucze bibliotek zachowują własną semantykę.
- Chwile zdarzeń: DateTimeOffset UTC, timestamptz(6), API RFC 3339 z Z; zegar przez TimeProvider. Prezentacja w strefie urządzenia. Bez konfiguracji stref budynków, godzin otwarcia i harmonogramów na tym etapie.
- Soft delete odłożony na czas po pilotażu (projekt techniczny, rozdział 13); panel nie usuwa rekordów biznesowych, marker QR wyłącza się przez IsActive. Elementy grafu JSONB usuwamy z draftu bez tombstone i kosza.
- Konta: jedna rola członka organizacji; zmiana hasła i blokada konta poleceniem CLI operatora, bez resetu przez e-mail i bez SMTP w pilotażu.
- Podkłady przechowywane w PostgreSQL (bytea), bez wolumenu aplikacji. Podkład: PNG/WebP, dłuższy bok maks. 4096 px, plik maks. 5 MiB.
- Edytor ma duplikowanie piętra.
- Walidatory .NET i TS uruchamiają wspólny zestaw przypadków z testdata/conformance/.
- Graf w jsonb jako string z jawną serializacją System.Text.Json; bez mapowania ToJson w EF Core.
- Klient pobiera current zwykłym fetch; rewalidację ETag wykonuje cache HTTP przeglądarki.
- Punkt decyzyjny po naniesieniu pierwszego piętra z połączeniami (autorka, po zadaniu 7): „kontynuujemy / zmieniamy założenia” na podstawie zmierzonego czasu przygotowania danych.
- Pełny offline, AR, beacony i ciągłe pozycjonowanie nie są implementowane w pilotażu.
- Edytor nie upraszcza technicznych planów; używa wcześniej przygotowanych podkładów. Źródłowe plany szpitala nigdy nie trafiają do repozytorium (.gitignore).
- Lokalnie: .NET z IDE, React przez Vite, PostgreSQL w Dockerze. Aspire i dodatkowy stos telemetrii poza początkową konfiguracją; podstawowe logi i korelacja błędów od początku.
- Autorka utrzymuje mapy, akceptuje trasy i publikuje zmiany; aktualizacje w ciągu kilku dni.

## Sposób pracy na zadaniach

1. Zadanie ma issue w GitHub Project (kolumny: Todo, In progress, In review, Done).
2. Praca odbywa się na gałęzi `task/NN-short-name` utworzonej z aktualnego `main`.
3. Zmiana kończy się PR do `main` z tytułem w konwencji Conventional Commits po angielsku i opisem zawierającym: zakres, sposób weryfikacji, odwołanie `Closes #<issue>` oraz sekcję „Security audit”.
4. **Audyt bezpieczeństwa przed każdym PR do `main`** składa się z dwóch części:
   - automatycznej w CI: skan sekretów, podatności zależności .NET i npm, analiza statyczna kodu, skan obrazu kontenera, a od zadania 11 skan dynamiczny wdrożenia testowego;
   - przeglądu zmian pod kątem bezpieczeństwa (Claude Code `/security-review` na diffie PR oraz checklista z szablonu PR: uwierzytelnienie i autoryzacja, izolacja organizacji, walidacja wejścia, ujawnianie danych, sekrety, nagłówki i CSP, rate limiting, zależności, anonimowość szpitala). Wynik i decyzje dla każdego znaleziska są zapisane w sekcji „Security audit” opisu PR.
5. Znaleziska wysokie i krytyczne blokują merge do czasu naprawy. Świadome przyjęcie ryzyka wymaga decyzji autorki zapisanej w PR.
6. Merge wykonuje autorka i to on jest jej akceptacją; PR nie wymaga zatwierdzenia (Approve), bo agenci otwierają PR z konta autorki, a GitHub nie pozwala zatwierdzić własnego PR. Agenci nie wykonują merge ani push na `main`.

Repozytorium jest publiczne (decyzja autorki z 30 listopada 2026 r.), więc ochrona gałęzi `main` (wymagany PR, wymagane zielone CI i CodeQL, zakaz force push i usuwania) jest egzekwowana technicznie przez rulesets GitHub. Publiczność repozytorium oznacza, że ani kod, ani dokumentacja, ani historia nie mogą zawierać sekretów, planów źródłowych, danych osobowych ani szczegółów z planów technicznych wykraczających poza zgodę szpitala na uproszczone mapy.

## Zależności i wykonawcy zadań

Zadanie można rozpocząć dopiero po zakończeniu (merge PR) zadań, od których zależy. „Agent” oznacza agenta AI pracującego według CLAUDE.md; działania na kontach autorki (GitHub, Railway, OVH) agent wykonuje wyłącznie po potwierdzeniu autorki w danej sesji albo wykonuje je autorka.

| Zadanie | Zależy od | Wykonawca |
|---|---|---|
| 1. Projekt UI | — | autorka z agentem (rozmowa projektowa); akceptacja autorki |
| 2. Repozytorium, Project, CI | — (repozytorium już utworzone) | agent przygotowuje pliki i konfigurację; ustawienia repozytorium i Project przez `gh` po potwierdzeniu autorki |
| 3. Kontrakt i szkielet | 2 | agent |
| 4. Silnik tras | 3 | agent |
| 5. Konta i zapis draftu | 3; ekran logowania dodatkowo 1 | agent |
| 6. Podkład i punkty | 1, 5 | agent |
| 7. Przejścia i podgląd | 4, 6 | agent; po merge punkt decyzyjny autorki |
| 8. Publikacja i QR | 5, 7 | agent |
| 9. Nawigacja pacjenta | 1, 4, 8 | agent |
| 10. Języki | 9 | agent |
| 11. Wdrożenie | 3 (próbne wdrożenie szkieletu); pełne po 8 | agent przygotowuje konfigurację; usługi Railway, DNS w OVH i sekrety — autorka albo agent po jej potwierdzeniu |
| 12. Dane i odbiór | 7, 8, 9, 11 | autorka (dane, spacery, testy z użytkownikami); agent pomocniczo |

Zadania 1 i 2 mogą przebiegać równolegle. Zadanie 4 może przebiegać równolegle z zadaniem 5 po zakończeniu zadania 3.

## Review Focus

1. Współrzędne kliknięcia po zoomie i odwróceniu osi y nadal wskazują to samo miejsce; test w zadaniu 6.
2. Otwarta stara publikacja i nowy draft nie mieszają markerów ani assetów; test w zadaniu 8.
3. Winda obsługująca wybrane kondygnacje i dwie różne windy nie tworzą nieistniejącego połączenia; test w zadaniu 4.
4. Bezpośredni URL do assetu lub endpointu innej organizacji nie ujawnia danych; test w zadaniu 5 i 8.
5. Nowe wejście QR po publikacji z usuniętym/dezaktywowanym startem nie zachowuje starej pozycji; test w zadaniu 9.
6. Logowanie administratora jest odporne na zgadywanie haseł i boty (rate limiting, lockout, logowanie dwuskładnikowe), adresu IP klienta nie da się podrobić nagłówkiem, a publiczne API nie pozwala na tani atak kosztowy; testy w zadaniach 3, 5 i 11.
7. Ścieżka pacjenta jest w pełni używalna czytnikiem ekranu i przy powiększeniu 200%; testy w zadaniach 9 i 10.

## Struktura plików i reguły

Poniższe ścieżki są planowanymi plikami, jeszcze nie istnieją (poza dokumentacją i .gitignore). Części .NET mieszczą się w jednym projekcie aplikacji; pakiet navigation nie importuje React, Leaflet ani fetch. Testy jednostkowe nie odtwarzają implementacji — sprawdzają warianty tras, prawa dostępu i spójność publikacji.

```text
Navilo.slnx
global.json                          # SDK 11.0.100, rollForward latestPatch
package.json                         # npm workspaces, skrypty zbiorcze
package-lock.json
compose.yaml                         # lokalny PostgreSQL
Dockerfile
railway.toml
CONTRIBUTING.md                      # konwencje: język kodu, snake_case, proces PR i audytu
SECURITY.md                          # zgłaszanie podatności, zakres ochrony
.github/workflows/{ci,security}.yml
.github/pull_request_template.md     # checklista Security audit
.github/dependabot.yml
src/Navilo.Api/
  Program.cs
  Contracts/BuildingPackageV1.cs
  Contracts/BuildingDraftDto.cs
  Security/{SecurityHeaders,RateLimiting,ClientIpResolver}.cs
  Identity/{AuthEndpoints,MfaEndpoints,MembershipAuthorization,UserProvisioningCommand}.cs
  Data/{NaviloDbContext,BuildingEntities}.cs
  Data/Migrations/
  Buildings/{DraftEndpoints,DraftService,GraphValidator}.cs
  Assets/{AssetEndpoints,IMapAssetStore,PostgresMapAssetStore}.cs
  Publishing/{PublishEndpoints,PublishService}.cs
  Public/{PublicEndpoints,QrEndpoints}.cs
apps/web/src/
  app/{router,api,i18n}.ts
  app/App.tsx
  design/{tokens.css,components}/    # tokeny i komponenty z projektu UI (zadanie 1)
  features/auth/LoginPage.tsx
  features/editor/{EditorPage,FloorMap,PointForm,RoutePreview}.tsx
  features/editor/{editorState,mapCoordinates}.ts
  features/navigation/{BuildingPage,QrEntryPage,RouteView}.tsx
  features/navigation/{routeSelection,publicApi}.ts
  locales/{pl,en-test}/navigation.json
packages/contracts/src/{generated,index}.ts
packages/navigation/src/{validate,findRoute,buildRouteSteps,index}.ts
tests/Navilo.Api.Tests/
packages/navigation/tests/
apps/web/src/features/editor/__tests__/
tests/e2e/                           # Playwright, w tym testy axe-core
testdata/{two-floor-package,seven-floor-package}.json
testdata/conformance/{valid,invalid}/   # wspólne przypadki walidatorów .NET i TS
testdata/maps/example-floor.png
docs/superpowers/specs/YYYY-MM-DD-navilo-ui-design.md
docs/ui/prototype/                   # klikalny prototyp HTML z zadania 1
docs/operations/{deployment,backup-restore,incident-bots,pilot-checklist}.md
docs/pilot/README.md                 # wyłącznie zanonimizowane podsumowania; pełne zapisy pilotażu poza repozytorium
```

Utworzenie katalogów, skryptów, konfiguracji i zależności należy do pierwszego zadania, które ich potrzebuje. Nie tworzyć pustych abstrakcji i projektów na przyszłość. Repozytorium git istnieje lokalnie; zdalne repozytorium i GitHub Project powstają w zadaniu 2. Każde zadanie kończy się PR zgodnie z sekcją „Sposób pracy na zadaniach”.

Weryfikacja zbiorcza po przygotowaniu narzędzi: `dotnet test Navilo.slnx`, `npm run check`, `npm run test:unit`, `npm run build`, `npm run test:e2e`. Testy API korzystają z osobnego kontenera PostgreSQL; seed e2e jest dostępny wyłącznie w środowisku testowym. Ten sam zestaw uruchamia CI.

## Task 1: Projekt interfejsu użytkownika

**Cel:** zaprojektować interfejs aplikacji pacjenta i edytora przed implementacją, tak aby zadania 5–10 implementowały zatwierdzony projekt, a nie projektowały UI w trakcie kodowania.

**Files:** Create: docs/superpowers/specs/YYYY-MM-DD-navilo-ui-design.md; docs/ui/prototype/ (statyczny, klikalny prototyp HTML/CSS bez backendu, na danych przykładowych, bez planów szpitala).

**Interfaces:** Consumes: PRD, projekt techniczny, persona użytkownika. Produces: zatwierdzony projekt UI — przepływy, ekrany, tokeny, komponenty, specyfikacja dostępności i zasady treści — używany przez zadania 5–10 jako źródło wymagań wizualnych i interakcyjnych.

- [ ] Przeprowadź rozmowę projektową z autorką (superpowers:brainstorming): kontekst użycia (rodzic z dzieckiem w nosidełku, stres, telefon w jednej ręce, podzielona uwaga), sposób dotarcia (QR w budynku, link przed wizytą), cele (oddziały, poradnie, inne lokalizacje), oczekiwany ton komunikatów, wzorce lubiane i nielubiane.
- [ ] Opisz przepływy pacjenta: QR → wybór celu → trasa; link → wybór startu i celu → trasa; zmiana wariantu; zmiana startu bez skanowania; brak trasy dla wariantu; nieaktywny QR; brak sieci i błąd pobierania; nowa publikacja w trakcie korzystania; cel na innym piętrze i zmiana poziomu w obrębie piętra.
- [ ] Opisz przepływy edytora: logowanie; wybór budynku i piętra; wgranie i kalibracja podkładu; dodawanie, przesuwanie i łączenie punktów; połączenia pionowe; duplikowanie piętra; cele i punkty QR; podgląd trzech wariantów; walidacja i publikacja; wydruk QR.
- [ ] Zaprojektuj ekrany aplikacji pacjenta (telefon, od 320 px): wejście z QR, wybór celu z wyszukiwarką, widok trasy (bieżący krok, lista kroków, mapa piętra), zmiana wariantu, stany błędów i pustych wyników. Zasady: obsługa jedną ręką (główne akcje w zasięgu kciuka), cele dotyku co najmniej 48×48 px, jeden krok widoczny naraz z możliwością rozwinięcia listy, instrukcja tekstowa jako źródło informacji, a mapa jako pomoc.
- [ ] Zaprojektuj ekrany edytora (komputer, mysz i klawiatura) ekrany logowania: hasło, kod z aplikacji uwierzytelniającej, pierwsza konfiguracja logowania dwuskładnikowego (kod QR z tekstową alternatywą klucza, kody odzyskiwania) oraz widok wydruku QR.
- [ ] Zdefiniuj tokeny projektu: paleta z kontrastem sprawdzonym narzędziem (tekst instrukcji ≥ 7:1, pozostały tekst ≥ 4.5:1, elementy graficzne ≥ 3:1), skala typografii w rem (bazowy tekst pacjenta co najmniej 18 px), odstępy, promienie, stany fokusu. Krój pisma z polskimi znakami i cyrylicą (ru, uk), hostowany lokalnie, bez zewnętrznych CDN (prywatność i CSP).
- [ ] Zdefiniuj prezentację trasy na mapie rozróżnialną bez koloru (grubość, wzór linii, znaczniki startu i celu z etykietą tekstową), oznaczenia windy, schodów i pochylni oraz zachowanie przy zmianie piętra.
- [ ] Spisz specyfikację dostępności: kolejność fokusu, role i etykiety ARIA, ogłaszanie zmiany kroku przez czytnik ekranu, działanie przy powiększeniu 200% i systemowym dużym tekście, `prefers-reduced-motion`, `prefers-color-scheme` i wymuszony wysoki kontrast, brak limitów czasu. Wymień scenariusze do testów automatycznych (axe-core) i ręcznych (VoiceOver, TalkBack).
- [ ] Spisz zasady treści: prosty język, krótkie zdania, odwołania do punktów orientacyjnych i oznakowania szpitala, spokojny ton, brak żargonu; limity długości dla tłumaczeń (en, ru, uk dłuższe od pl).
- [ ] Zbuduj klikalny prototyp w docs/ui/prototype/ na danych przykładowych; sprawdź go na fizycznym telefonie i przez axe-core. Prototyp jest materiałem do decyzji, nie kodem produkcyjnym.
- [ ] Przedstaw projekt i prototyp autorce; wprowadź poprawki do akceptacji. Zatwierdzony dokument UI jest warunkiem rozpoczęcia zadań 5–10.
- [ ] PR: `docs: add approved user interface design` (po utworzeniu repozytorium w zadaniu 2; audyt bezpieczeństwa obejmuje brak danych szpitala w prototypie).

## Task 2: Repozytorium GitHub, Project, CI i bazowy audyt bezpieczeństwa

**Cel:** od pierwszej zmiany kodu każda zmiana przechodzi przez PR, CI i audyt bezpieczeństwa, a postęp jest widoczny w GitHub Projects. Zadanie jest niezależne od zadania 1 i może być realizowane równolegle.

**Files:** Create: CONTRIBUTING.md, SECURITY.md, .github/workflows/ci.yml, .github/workflows/security.yml, .github/pull_request_template.md, .github/dependabot.yml. Modify: .gitignore.

**Interfaces:** Produces: zdalne repozytorium, GitHub Project z issue dla zadań 1–12, workflow CI uruchamiany na każdym PR i push do `main`, szablon PR z sekcją „Security audit”, konwencje zapisane w CONTRIBUTING.md.

- [x] GitHub CLI zainstalowany; autorka zalogowana przez `gh auth login` (HTTPS, zakresy `repo`, `project`, `workflow`) — wykonane 30 listopada 2026 r. Agent nigdy nie wpisuje danych logowania.
- [x] Repozytorium publiczne utworzone i historia wypchnięta 30 listopada 2026 r.: wszystkie commity mają adres e-mail no-reply GitHub (ustawiony lokalnie w konfiguracji repozytorium), historia sprawdzona pod kątem informacji identyfikujących szpital i plików planów. Zasady publikacji (no-reply, anonimowość, brak planów źródłowych) zapisz w CONTRIBUTING.md.
- [ ] Utwórz GitHub Project „Navilo pilot” z kolumnami Todo, In progress, In review, Done; utwórz issue dla zadań 1–12 z listą kroków z tego planu i dodaj je do projektu. Status zadania aktualizuje się przy otwarciu i merge PR.
- [ ] Skonfiguruj ruleset dla `main` (wymagany PR z liczbą wymaganych zatwierdzeń 0, wymagane statusy CI i CodeQL, zakaz force push i usuwania) przez `gh api` po potwierdzeniu autorki. Wymagane zatwierdzenia muszą wynosić 0: agenci otwierają PR z konta autorki, a GitHub nie pozwala zatwierdzić własnego PR — akceptacją autorki jest merge; repozytorium jest publiczne, więc reguły są egzekwowane technicznie. Włącz secret scanning z push protection, Dependabot alerts i private vulnerability reporting.
- [ ] CI (`ci.yml`): wyzwalane na PR i push do `main`; na tym etapie zawiera kontrolę formatowania dokumentów i zadanie, które zawiedzie przy obecności plików źródłowych planów w repozytorium. Kolejne zadania dopisują joby .NET (build, testy z PostgreSQL jako service container) i npm (check, unit, build, e2e z axe-core).
- [ ] Bezpieczeństwo w CI (`security.yml`): gitleaks dla całej historii i każdego PR; skan podatności zależności (`dotnet list package --vulnerable --include-transitive`, `npm audit --audit-level=high`) z blokadą przy znaleziskach wysokich; analiza statyczna CodeQL (C#, JavaScript/TypeScript, GitHub Actions); w ustawieniach repozytorium włączone secret scanning z push protection, Dependabot alerts i private vulnerability reporting; Trivy dla obrazu kontenera od chwili powstania Dockerfile. Dependabot dla NuGet, npm i GitHub Actions; akcje przypięte do SHA.
- [ ] Szablon PR z sekcjami: Summary, Verification, Security audit (checklista z sekcji „Sposób pracy na zadaniach” i miejsce na wynik `/security-review`), Accessibility (dla zmian UI).
- [ ] CONTRIBUTING.md: język kodu i komentarzy, Conventional Commits, nazewnictwo gałęzi, snake_case w bazie, proces PR i audytu, zakaz commitowania planów źródłowych i sekretów.
- [ ] Zweryfikuj na próbnym PR, że CI i skany bezpieczeństwa uruchamiają się i blokują PR z celowo dodanym fałszywym sekretem; usuń próbny PR bez merge.
- [ ] PR: `ci: add repository workflow, security scanning and project tracking`.

## Task 3: Kontrakt budynku, działający szkielet i bazowe zabezpieczenia aplikacji

**Files:** Create: global.json, Navilo.slnx, package.json, compose.yaml, Dockerfile; src/Navilo.Api/Program.cs, Observability/RequestDiagnostics.cs, Security/SecurityHeaders.cs, Security/RateLimiting.cs, Security/ClientIpResolver.cs, Contracts/BuildingPackageV1.cs, Contracts/BuildingDraftDto.cs, Contracts/UtcInstantJsonConverter.cs; packages/contracts/src/generated.ts, index.ts; testdata/two-floor-package.json, testdata/conformance/; tests/Navilo.Api.Tests/ContractTests.cs, ConformanceTests.cs, DiagnosticsTests.cs, DateTimeContractTests.cs, SecurityHeadersTests.cs, RateLimitingTests.cs; packages/navigation/tests/contract.test.ts, conformance.test.ts. Modify: .github/workflows/ci.yml, security.yml.

**Interfaces:** Produces: BuildingPackageV1 i BuildingDraftDto z projektu technicznego; `LocalizedText = Record<string,string>`; `validatePackage(value: unknown): PackageValidationResult`, gdzie wynik to `{ok:true,package:BuildingPackageV1}` lub `{ok:false,errors:ValidationIssue[]}`. ValidationIssue = `{code:string,path:string}`. Lokalny GET /health/live zwraca 200. Backend udostępnia dokument OpenAPI do generowania typów; publicznego endpointu z danymi przykładowego szpitala nie dodajemy.

- [ ] Utwórz projekty i minimalne skrypty budowania; global.json przypina SDK 11.0.100 (rollForward: latestPatch), TargetFramework net11.0; przypnij wersje pakietów, npm workspaces i lockfile. Skrypt `npm run contracts:generate` używa openapi-typescript do odtworzenia generated.ts z eksportowanego OpenAPI.
- [ ] Ustaw lokalny workflow: PostgreSQL (≥ 16, ta sama wersja główna co na Railway) przez `docker compose up -d`, API z IDE lub `dotnet run --project src/Navilo.Api`, frontend przez `npm run dev --workspace @navilo/web`. Compose uruchamia na start bazę, nie cały stos aplikacji.
- [ ] Uwzględnij w kontrakcie zmiany poziomu w obrębie kondygnacji zgodnie z decyzją autorki z 30 listopada 2026 r. (projekt techniczny, rozdział 15): krawędzie `steps` (wykluczane w noStairs) i `ramp` (dozwolona we wszystkich wariantach) w obrębie jednego piętra, bez connectorId; platforma między poziomami tego samego piętra jako `elevator` z własnym connectorId i dokładnie dwoma węzłami na tym piętrze. Dodaj przypadki conformance: `steps`/`ramp` między różnymi piętrami, `steps`/`ramp` z connectorId oraz platforma z więcej niż dwoma węzłami dają błąd; fixture two-floor-package zawiera co najmniej jedną krawędź `steps` i jedną `ramp`. Krawędzie `steps` i `ramp` mają wymagane pole `levelChange: 'up' | 'down'` opisujące zmianę poziomu przy przejściu from→to (przy przejściu odwrotnym kierunek się odwraca); dla pozostałych rodzajów `levelChange` jest null. Pole nie zawiera rzędnych.
- [ ] Zapisz dwa testy: .NET deserializuje fixture i serializuje bez utraty id; TS sprawdza schemaVersion=1, mainStartNodeId, floorId i connectorId oraz odrzuca schemaVersion=999 i dangling reference. Fixture ma dwa piętra, windę, schody, korytarze, start i cel.
- [ ] Uruchom `dotnet test --filter FullyQualifiedName~ContractTests` i `npm run test:unit --workspace @navilo/navigation -- contract.test.ts`; potwierdź RED na brakującym kontrakcie/walidatorze, nie błędzie konfiguracji runnera.
- [ ] Utwórz testdata/conformance/ według formatu z rozdziału 3 projektu technicznego: valid/ (min. two-floor-package) oraz invalid/ z przypadkami schemaVersion=999 (zakres `package`) i dangling reference (zakres `graph`); każdy przypadek invalid ma plik oczekiwań `{scope, errors:[{code,path}]}`, gdzie path to JSON Pointer (RFC 6901, np. `/edges/3/connectorId`). Vitest (conformance.test.ts) sprawdza wszystkie przypadki od tego zadania. xUnit (ConformanceTests) w tym zadaniu sprawdza tylko deserializację i serializację bez strat przypadków valid/; przypadki invalid/ o zakresie `graph` zaczyna sprawdzać w zadaniu 5, gdy powstaje GraphValidator. Przypadki o zakresie `package` (np. schemaVersion, publicMarkers, assets) sprawdza tylko TypeScript, bo backend sam buduje pakiet. Kody błędów są wspólne i opisane w testdata/conformance/README.md.
- [ ] Zaimplementuj rekordy DTO i `validatePackage`; opublikuj DTO w OpenAPI i wygeneruj typy. DTO muszą zawierać mainStartNodeId, publicMarkers, connectorId, levelChange i unavailableReason wskazane w projekcie technicznym. BuildingGraphDraft dopuszcza dane nieukończone zgodnie z rozdziałem 3 projektu technicznego (pola nullable w drafcie); BuildingPackageV1 nie ma pól nullable poza wskazanymi w kontrakcie.
- [ ] DateTimeContractTests: 2026-10-29T12:34:56+02:00 normalizuje się do 2026-10-29T10:34:56Z; chwila bez Z/offsetu jest odrzucona, a null akceptowany wyłącznie dla pola opcjonalnego. Zapisz RED, dodaj UtcInstantJsonConverter : JsonConverter<DateTimeOffset> z zasadami projektu, następnie GREEN. publishedAt ma kontrakt string/date-time; nie dodajemy pola strefy do danych budynku ani fixture.
- [ ] Ustal tworzenie UUID v7: Guid.CreateVersion7() w .NET oraz generator v7 z biblioteki uuid w TypeScript, z wersją przypiętą w lockfile. Rzeczywiste fixture kontraktu zawierają poprawne UUID v7; czytelne nazwy w opisach testów są aliasami, nie formatem ID przesyłanego w API.
- [ ] DiagnosticsTests: błąd testowego endpointu daje generyczny ProblemDetails z traceId, ten sam identyfikator znajduje się w przechwyconym logu wyjątku, a szczegóły wyjątku nie trafiają do odpowiedzi produkcyjnej. Potwierdź RED, dodaj centralną obsługę błędów i logi ILogger, następnie GREEN. Endpoint wywołujący błąd istnieje tylko w hostcie testowym.
- [ ] SecurityHeadersTests i RateLimitingTests (RED, potem GREEN): każda odpowiedź ma Content-Security-Policy `default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:; frame-ancestors 'none'` (bez `unsafe-inline`, `unsafe-eval` i bez wyjątków dla zewnętrznych domen), Strict-Transport-Security w produkcji, X-Content-Type-Options `nosniff`, Referrer-Policy `strict-origin-when-cross-origin`, Permissions-Policy wyłączającą nieużywane API; brak nagłówka Server i X-Powered-By. Limit rozmiaru żądania i globalny rate limiter per IP (ASP.NET Core RateLimiter) zwraca 429 z Retry-After; health endpoints są wyłączone z limitu. Adres IP klienta wyznacza jeden komponent ClientIpResolver: domyślnie adres połączenia, a źródło z nagłówka brzegu hostingu włączane konfiguracją (ustawiane i weryfikowane w zadaniu 11); test sprawdza, że przy domyślnej konfiguracji podrobiony nagłówek X-Forwarded-For lub X-Real-IP nie zmienia adresu.
- [ ] Przygotuj minimalny produkcyjny Dockerfile dla hosta .NET 11 (obraz runtime aspnet:11.0, użytkownik bez uprawnień root), a po dodaniu frontendu rozszerz o jego build i wwwroot. Wykonaj `docker build -t navilo:pilot .` i sprawdź /health/live przy porcie runtime. Zaplanuj próbne wdrożenie Railway po przeglądzie konfiguracji i kosztów. Nie konfiguruj dashboardu ani OTLP na tym etapie.
- [ ] Rozszerz CI o joby .NET i npm oraz Trivy dla obrazu; dodaj sprawdzenie, że ponowne wygenerowanie kontraktu nie daje różnic.
- [ ] Powtórz testy, `npm run contracts:generate` oraz `npm run check`; wynik GREEN, ponowne generowanie bez różnic w pliku typów.
- [ ] PR: `feat: define versioned building contract and secure application skeleton` (audyt bezpieczeństwa).

## Task 4: Silnik tras i instrukcje niezależne od interfejsu

**Files:** Create: packages/navigation/src/findRoute.ts, buildRouteSteps.ts, messages/{pl,en-test}.json, index.ts; packages/navigation/tests/findRoute.test.ts, buildRouteSteps.test.ts; testdata/seven-floor-package.json. Modify: kontrakt tylko jeśli przegląd projektu wymaga korekty przed pierwszą publikacją.

**Interfaces:** Consumes: BuildingPackageV1. Produces: `findRoute(pkg: BuildingPackageV1, request: RouteRequest): RouteResult` oraz `buildRouteSteps(pkg: BuildingPackageV1, route: RouteResult, locale: string): RouteStep[]`. RouteRequest = `{startNodeId:string,destinationId:string,mode:'optimal'|'noElevators'|'noStairs'}`. RouteResult to dyskryminowana unia ze status ok/alreadyAtDestination/noRoute/invalidInput; ok zawiera nodeIds:string[], traversals:{edgeId:string,reversed:boolean}[], totalCostSeconds:number, floorSegments:{floorId:string,nodeIds:string[]}[]. RouteStep = `{id:string,maneuver:'start'|'straight'|'left'|'right'|'uTurn'|'elevator'|'stairs'|'steps'|'ramp'|'arrive',floorId:string,toFloorId:string|null,distanceMeters:number|null,levelChange:'up'|'down'|null,landmarkNodeId:string|null,text:string,nodeIds:string[]}` — pola strukturalne pozwalają UI dobrać ikonę i tekst dla czytnika ekranu bez parsowania `text`. Szablony instrukcji są katalogami komunikatów w pakiecie navigation (`messages/pl.json`, `messages/en-test.json`), formatowanymi własną prostą funkcją z parametrami i fallbackiem do pl, bez zależności od i18next; ich treść jest robocza do czasu zatwierdzenia zasad treści w zadaniu 1 i może zostać zmieniona bez zmiany kodu. Błędny pakiet daje invalidInput bez rzucania nieobsłużonego wyjątku.

- [ ] Napisz testy zachowania, w tym następujące asercje na fixture z nazwanymi identyfikatorami:

```ts
const recommended = findRoute(pkg, optimal);
const stairsOnly = findRoute(pkg, noElevators);
expect(recommended.status).toBe('ok');
expect(stairsOnly.status).toBe('ok');
if (recommended.status !== 'ok' || stairsOnly.status !== 'ok') throw new Error('Expected routes');
expect(recommended.traversals.map(x => x.edgeId)).toContain(fixtureIds.lift01);
expect(stairsOnly.traversals.map(x => x.edgeId)).not.toContain(fixtureIds.lift01);
expect(findRoute(closedLiftPackage, noStairs).status).toBe('noRoute');
expect(findRoute(pkg, sameStartAndGoal).status).toBe('alreadyAtDestination');
```

- [ ] Dodaj testy: jednokierunkowy korytarz nie działa wstecz; winda bez połączenia na piętro 3 nie staje się osiągalna przez podobne współrzędne; zmiana windy nalicza drugie wejście, pozostanie w tej samej nalicza jedno; reverseInstructionOverride działa tylko w odwrotnym kierunku, a brak override uruchamia generację automatyczną; brak en spada do pl; kolejne odcinki tej samej windy scalają się w jeden krok. Nieznane id, wyłączone krawędzie, cykl i brak drogi mają jawne wyniki. Krawędzie `steps` są wykluczane w noStairs, a `ramp` pozostaje dostępna we wszystkich wariantach; platforma na tym samym piętrze jest wykluczana w noElevators i nalicza tylko koszt wejścia; instrukcja dla `steps` i `ramp` mówi o zmianie poziomu w kierunku wynikającym z `levelChange` i kierunku przejścia (np. „Zejdź po kilku stopniach”, „Idź pochylnią w górę”); test sprawdza oba kierunki tej samej krawędzi.
- [ ] Testy instrukcji bez ręcznych tekstów: współliniowe odcinki scalają się z sumą długości; droga (0,10)→(10,10)→(10,0) daje skręt w lewo, a (0,10)→(10,10)→(10,20) w prawo w układzie y w dół. Odwrócenie trasy przelicza manewry od nowa. Sprawdź progi 30°/150°, reset orientacji po windzie, brak względnego skrętu na nieznanym początku oraz zachowanie granic override. Generator nie wykonuje wywołań AI ani API.
- [ ] Dodaj test topologii (jako przypadki w testdata/conformance/, aby te same reguły sprawdzał później GraphValidator w .NET): jeden węzeł windy z dwoma connectorId daje invalidInput; dwie windy z osobnymi węzłami i korytarzem są poprawne. Sprawdź granicę najwyżej 2 stanów na węzeł w poprawnym grafie z wieloma windami; limit 5 000/15 000 nie może ukrywać nieograniczonej ekspansji stanów.
- [ ] Uruchom `npm run test:unit --workspace @navilo/navigation`; potwierdź RED.
- [ ] Zaimplementuj Dijkstrę na stanach (nodeId, elevatorConnectorId|null) i rekonstrukcję traversals; koszty i reset stanu zgodnie z projektem. Filtruj ograniczenia przed rozważeniem krawędzi; stabilnie rozstrzygaj remisy. `buildRouteSteps` nie wnioskuje bieżącej pozycji ani kierunku patrzenia ze skanu QR.
- [ ] Uruchom testy i `npm run check`; wynik GREEN. Pomiar 5 000 węzłów/15 000 krawędzi wykonaj później na telefonie w zadaniu 12, bez niestabilnego testu czasu w CI.
- [ ] PR: `feat: add browser route engine and instructions` (audyt bezpieczeństwa).

## Task 5: Konta, izolacja danych i trwały zapis wersji roboczej

**Files:** Create: src/Navilo.Api/Data/NaviloDbContext.cs, BuildingEntities.cs, AuditSaveChangesInterceptor.cs, Data/Migrations/; Identity/AuthEndpoints.cs, MfaEndpoints.cs, MembershipAuthorization.cs, UserProvisioningCommand.cs; Buildings/DraftEndpoints.cs, DraftService.cs, GraphValidator.cs; tests/Navilo.Api.Tests/{Authentication,LoginProtection,Mfa,Draft,OrganizationIsolation,Audit,NamingConvention}Tests.cs; apps/web/src/app/api.ts, features/auth/LoginPage.tsx.

**Zakres po przeglądzie (29 października 2026 r.):** bez soft delete, bez resetu hasła przez e-mail, bez IEmailSender/SMTP, bez ról Owner/Editor, bez macierzy stref czasowych i testów precyzji mikrosekund. Zmiana hasła i blokada konta są poleceniami CLI operatora.

**Interfaces:** Consumes: BuildingDraftDto i publiczny kontrakt; projekt UI ekranu logowania z zadania 1. Produces: endpointy auth, list/create building i GET/PUT draft opisane w projekcie. `DraftService.SaveAsync(Guid buildingId, long expectedVersion, BuildingGraphDraft graph, IReadOnlyList<QrMarkerDraft> markers, ClaimsPrincipal actor, CancellationToken ct): Task<SaveDraftResult>`. SaveDraftResult: Saved(version), Conflict, NotFound lub Invalid(issues). `GraphValidator.Validate(BuildingGraphDraft graph, ValidationMode mode): IReadOnlyList<ValidationIssue>`; `ValidationMode.Save` sprawdza tylko integralność (unikalne id, poprawne odwołania, skończone liczby, topologia łączników) i odrzuca zapis kodem 400; `ValidationMode.Publish` dodatkowo kompletność (niepuste nazwy pl, mainStartNodeId, skalibrowane piętra z assetem, osiągalność celów) i blokuje tylko publikację. Brak instrukcji nie jest błędem w żadnym trybie.

- [ ] Testy HTTP na PostgreSQL: anonimowy draft=401; użytkownik A nie czyta/edytuje budynku B (404); oba równoczesne zapisy expectedVersion=1 dają jeden 200 i jeden 409; niepoprawne odniesienia=400; /api/auth/register=404; zapis bez CSRF odrzucony; błędne logowanie daje generyczny komunikat, a seria błędnych prób włącza lockout.
- [ ] LoginProtectionTests: endpoint logowania i weryfikacji kodu dwuskładnikowego mają osobny, ostry limit per IP i per konto (np. 5 prób na minutę) z odpowiedzią 429; błędne kody liczą się do lockout; czas odpowiedzi dla nieistniejącego i istniejącego konta nie ujawnia istnienia konta.
- [ ] MfaTests (logowanie dwuskładnikowe TOTP z ASP.NET Core Identity, decyzja autorki z 30 listopada 2026 r.): poza środowiskiem Development poprawne hasło bez kodu nie tworzy sesji uprawniającej do API administracyjnego; konto bez skonfigurowanego MFA po podaniu hasła może wyłącznie przejść konfigurację (klucz, kod QR, potwierdzenie pierwszym kodem, 10 jednorazowych kodów odzyskiwania pokazanych raz); poprawny kod lub kod odzyskiwania kończy logowanie; kod odzyskiwania nie działa drugi raz; kod spoza okna czasu jest odrzucany (FakeTimeProvider). W środowisku Development MFA jest wyłączone konfiguracją; aplikacja w innym środowisku odmawia startu, jeśli konfiguracja próbuje je wyłączyć. Testy integracyjne działają w środowisku Testing z włączonym MFA i pomocnikiem generującym kody ze znanego klucza.
- [ ] NamingConventionTests: model EF ma wszystkie nazwy tabel, kolumn, kluczy, indeksów i FK w snake_case, także dla tabel Identity i Data Protection; migracja tworzy takie same nazwy. Najpierw użyj pakietu EFCore.NamingConventions (`UseSnakeCaseNamingConvention()`) w wersji zgodnej z EF Core 11. Jeżeli pakiet nie ma zgodnej wersji, nie daje się zainstalować, nie obejmuje tabel Identity i Data Protection albo test nie przechodzi — zatrzymaj zadanie i zapytaj autorkę, co zrobić. Nie wprowadzaj własnej konwencji ani obejść bez jej decyzji (decyzja z 30 listopada 2026 r.).
- [ ] Dodaj test autorstwa: utworzenie budynku przez A ustawia CreatedBy=UpdatedBy=A.Id; zapis przez uprawnioną osobę B zachowuje CreatedBy i CreatedAt, a zmienia UpdatedBy na B.Id i UpdatedAt. Wartości pochodzą z backendu; pola autorów przesłane przez klienta nie mogą ich nadpisać. Odrzucony zapis nie zmienia metadanych.
- [ ] Rozszerz audyt na Organization, OrganizationMember, ApplicationUser, MapAsset i QrMarker przez IAuditableEntity i wspólny SaveChangesInterceptor. BuildingRevision ma CreatedAt/CreatedBy oraz PublishedAt/PublishedBy bez sztucznej edycji. Przetestuj aktora z sesji, UTC, operację bootstrap bez istniejącego użytkownika i atomowy zapis draftu omijający SaveChanges — ten ostatni musi jawnie ustawić Updated* w tej samej transakcji. Techniczne tabele Identity/Data Protection pozostają zgodne z bibliotekami.
- [ ] Dodaj test z FakeTimeProvider: jedna operacja ma tę samą chwilę CreatedAt/UpdatedAt; po przesunięciu zegara zmienia się tylko UpdatedAt. Pola chwil są mapowane na timestamptz, a DateTimeOffset po odczycie z PostgreSQL ma Offset=0.
- [ ] Uruchom `dotnet test --filter "FullyQualifiedName~AuthenticationTests|FullyQualifiedName~LoginProtectionTests|FullyQualifiedName~DraftTests|FullyQualifiedName~OrganizationIsolationTests|FullyQualifiedName~AuditTests|FullyQualifiedName~NamingConventionTests"`; potwierdź RED.
- [ ] Zaimplementuj Identity, jawne endpointy bez publicznego register, autoryzację każdego buildingId, transakcyjny zapis JSONB z numerem wersji i migrację. DraftJson/PayloadJson są właściwościami string z HasColumnType("jsonb"); serializacja przez System.Text.Json z tymi samymi opcjami co API, bez ToJson/owned types EF. Od tego zadania ConformanceTests w .NET sprawdzają także wszystkie przypadki invalid/ o zakresie `graph` (GraphValidator w trybie Publish na grafie wyodrębnionym z pakietu) i wszystkie muszą przejść. Dodaj polecenia operatora (CLI w tym samym projekcie): utworzenie konta z członkostwem, zmiana hasła (odświeża security stamp), blokada konta przez lockout Identity oraz reset MFA konta (np. po utracie telefonu; wymusza ponowną konfigurację przy następnym logowaniu i unieważnia sesje). Hasła nie trafiają do logów, historii poleceń ani repozytorium — polecenie wczytuje je z wejścia, nie z argumentu. Polityka haseł: minimum 14 znaków, sprawdzenie na liście haseł skompromitowanych nie jest wymagane w pilotażu.
- [ ] Skonfiguruj Identity z kluczami Guid, w tym użytkownikami i odwołaniami audytowymi. Test integracyjny sprawdza wersję 7 nowych ID oraz typ uuid relacyjnych kolumn PK/FK w PostgreSQL; odczyt JSON API nadal zwraca standardowe ciągi UUID. Jawne v7 nie może zależeć od domyślnego generatora EF/Identity.
- [ ] Dodaj React LoginPage zgodnie z projektem UI (hasło, kod dwuskładnikowy lub kod odzyskiwania, pierwsza konfiguracja MFA z kodem QR i tekstową wersją klucza dla czytników ekranu) i klient API: CSRF przed zapisem i ponowne pobranie tokenu CSRF po login/logout, obsługa 401/409/429, bez tokenów sesji w localStorage. Cookie administratora: HttpOnly, Secure, SameSite=Strict, prefiks `__Host-`. Data Protection zgodnie z projektem.
- [ ] Powtórz testy HTTP i `npm run check`; wynik GREEN; restart testowej aplikacji z zachowaniem kluczy nie wylogowuje poprawnej sesji, logout i zmiana hasła poleceniem operatora uniemożliwiają dalsze użycie sesji po walidacji security stamp.
- [ ] PR: `feat: secure building drafts with identity and organization access` (audyt bezpieczeństwa ze szczególnym uwzględnieniem uwierzytelnienia, autoryzacji i izolacji organizacji).

## Task 6: Podkład, kalibracja i edycja punktów

**Files:** Create: src/Navilo.Api/Assets/AssetEndpoints.cs, IMapAssetStore.cs, PostgresMapAssetStore.cs; migracja tabeli map_asset_content; apps/web/src/features/editor/EditorPage.tsx, FloorMap.tsx, PointForm.tsx, mapCoordinates.ts, editorState.ts; apps/web/src/design/ (tokeny i komponenty z projektu UI); tests/Navilo.Api.Tests/AssetTests.cs; apps/web/src/features/editor/__tests__/mapCoordinates.test.ts; tests/e2e/editor-points.spec.ts.

**Interfaces:** Consumes: zatwierdzony projekt UI z zadania 1 (ekrany edytora, tokeny, komponenty). `IMapAssetStore.PutAsync(Guid assetId,Stream content,CancellationToken ct): Task`, wywoływane w tej samej transakcji co zapis rekordu MapAsset; `OpenReadAsync(Guid assetId,CancellationToken ct): Task<Stream?>`. Implementacja PostgresMapAssetStore zapisuje bajty w map_asset_content (bytea); metadane assetu nie wczytują treści. `toLeaflet(p:{x:number,y:number}): [number,number]`, `fromLeaflet(p:{lat:number,lng:number}): {x:number,y:number}`; `calibrateFloor(pixelA:Point,pixelB:Point,distanceMeters:number,imageSize:Size): FloorExtent`. FloorMap otrzymuje floor, nodes, selectedNodeId i callbacki onAddPoint(Point), onMovePoint(nodeId,Point), onSelectPoint(nodeId); nie zapisuje do API samodzielnie.

- [ ] Napisz asercję `expect(fromLeaflet({lat:-15,lng:20})).toEqual({x:20,y:15})`. Test kalibracji: 100 px odpowiada 10 m, więc obraz 1000×500 px ma 100×50 m; odległość 0, ujemna lub dwa identyczne punkty daje błąd. Test uploadu odrzuca plik podszywający się pod PNG i przekroczenie 5 MiB lub 4096 px na dłuższym boku oraz ignoruje nazwę pliku klienta; nieudana transakcja nie zostawia wiersza w map_asset_content; odczyt zwraca bajty identyczne z wysłanymi (Sha256). Odpowiedź z plikiem ma Content-Type ustalony przez backend i `X-Content-Type-Options: nosniff`.
- [ ] Uruchom `npm run test:unit --workspace @navilo/web -- mapCoordinates.test.ts` oraz `dotnet test --filter FullyQualifiedName~AssetTests`; potwierdź RED.
- [ ] Wprowadź tokeny i bazowe komponenty z projektu UI do apps/web/src/design/; komponenty nie zawierają tekstów na sztywno (i18n).
- [ ] Zaimplementuj endpointy podkładów oraz konwersję współrzędnych. Dodaj wybór piętra, nazwy/order, dwupunktową kalibrację, tryb przesuwania mapy i dodawania punktów. Format edytora PNG/WebP; plik źródłowy CAD/PDF pozostaje poza aplikacją.
- [ ] Zaimplementuj drag punktu, formularz typu/nazwy/opisu i zapis/reload przez kontrakt zadania 5. Blokuj zmianę skali piętra zawierającego węzły. Wskaż niezapisane zmiany. Wszystkie operacje edytora mają odpowiedniki klawiaturowe opisane w projekcie UI.
- [ ] E2E: dodaj punkt, przesuń go, zmień zoom, zapisz i odśwież; punkt pozostaje w tym samym miejscu względem podkładu i etykieta nie znika. Odczyt assetu innej organizacji=404. Test axe-core ekranu edytora bez naruszeń poziomu AA. Uruchom powyższe testy i `npm run test:e2e -- editor-points.spec.ts`; wynik GREEN.
- [ ] PR: `feat: add calibrated floor and point editor` (audyt bezpieczeństwa ze szczególnym uwzględnieniem uploadu plików).

## Task 7: Przejścia, piętra, cele i podgląd instrukcji

**Files:** Create: apps/web/src/features/editor/RoutePreview.tsx, ConnectionsPanel.tsx, DestinationForm.tsx; tests/e2e/editor-routes.spec.ts; apps/web/src/features/editor/__tests__/editorState.test.ts. Modify: editorState.ts, EditorPage.tsx, PointForm.tsx, FloorMap.tsx, GraphValidator.cs.

**Interfaces:** Consumes: projekt UI z zadania 1, kontrakty z zadania 3, API zapisu z 5, silnik z 4. Produces: `connectNodes(state:EditorState,fromId:string,toId:string,options:ConnectionOptions): EditorCommandResult`; `deleteNode(state:EditorState,nodeId:string,confirmEdges:boolean): EditorCommandResult`. Result = Updated(state) | RequiresEdgeConfirmation(edgeIds) | BlockedByActiveQr(markerIds) | Invalid(issue). `duplicateFloor(state:EditorState,sourceFloorId:string,options:{label:LocalizedText,order:number,linkConnectors:boolean}): EditorCommandResult` zgodnie z rozdziałem 10 projektu technicznego. ConnectionsPanel edytuje kind/connectorId, kierunkowość, isEnabled i opcjonalne wskazówki kierunkowe. DestinationForm mapuje cel na węzeł wejścia.

- [ ] Testy: kliknięcie tła w trybie łączenia nie dodaje punktu; usunięcie punktu z krawędziami wymaga potwierdzenia i usuwa odwołania; aktywny QR blokuje usunięcie. Połączenie windy do nieistniejącego piętra nie zapisuje się. Dwie różne windy mają różne connectorId.
- [ ] Testy duplikowania piętra: kopia ma nowe UUID v7 wszystkich punktów i krawędzi, te same współrzędne, typy, nazwy, assetId i wymiary; kopiuje tylko krawędzie korytarzowe w obrębie piętra źródłowego; nie kopiuje celów, markerów QR, isPublicStart ani override. Przy linkConnectors=true każdy skopiowany punkt windy/schodów jest połączony z odpowiednikiem krawędzią tego samego connectorId; przy false zostaje bez połączenia pionowego, a walidator ostrzega. Łańcuch 1→2→3 daje poprawną topologię łączników (najwyżej jeden węzeł connectora na piętro), a findRoute znajduje trasę windą z piętra 1 na 3. Order kolidujący z istniejącym piętrem daje Invalid.
- [ ] Uruchom `npm run test:unit --workspace @navilo/web -- editorState.test.ts`; potwierdź RED.
- [ ] Dodaj tryb łączenia, edycję przejść, formularz powiązań między piętrami, celów i punktów startowych oraz wybór mainStartNodeId. Korytarz łączy punkty tego samego piętra; zakręt jest kolejnym węzłem. Dodaj polecenie „Duplikuj piętro” z formularzem etykiety, order i opcją łączenia łączników. Edytor pozwala tworzyć krawędzie `steps` i `ramp` w obrębie piętra oraz platformę między poziomami tego samego piętra, z czytelnym oznaczeniem na mapie edytora.
- [ ] Dodaj podgląd automatycznie generowanych instrukcji dla trzech wariantów, używający bezpośrednio findRoute/buildRouteSteps. Pola forwardInstructionOverride/reverseInstructionOverride są opcjonalne i domyślnie puste. Pozwalają dopisać wskazówki przy nietypowym przejściu; edytor pokazuje wynikowy krok i ostrzega o początku/wyjściu z łącznika bez czytelnego odniesienia. Nie wymaga opisania każdej krawędzi w obu kierunkach.
- [ ] E2E: utwórz dwa piętra, dwa wejścia i windę/schody, wyznacz trzy warianty, wyłącz windę i zobacz noRoute w noStairs. Zduplikuj piętro, zapisz i odśwież; kopia i jej połączenia pionowe są zachowane. Zapis i reload zachowują połączenia. Test axe-core paneli edytora. `npm run test:e2e -- editor-routes.spec.ts`, testy jednostkowe i API dają GREEN.
- [ ] PR: `feat: connect floors, duplicate floors and preview navigation in editor` (audyt bezpieczeństwa).
- [ ] **Punkt decyzyjny (autorka, po merge tego zadania; nie jest częścią PR):** autorka nanosi w edytorze pierwsze rzeczywiste piętro wraz z połączeniami i mierzy czas uproszczenia podkładu oraz naniesienia grafu. Na tej podstawie decyduje „kontynuujemy” albo ustala dodatkową pomoc, zmianę terminu lub uzgodnioną zmianę zakresu (projekt techniczny, rozdział 11). Wynik zapisuje w prywatnych notatkach poza repozytorium; zanonimizowane podsumowanie trafia do docs/pilot/README.md.

## Task 8: Niezmienna publikacja i trwałe QR

**Files:** Create: src/Navilo.Api/Publishing/PublishEndpoints.cs, PublishService.cs; Public/PublicEndpoints.cs, QrEndpoints.cs; tests/Navilo.Api.Tests/{Publishing,PublicAsset,Qr}Tests.cs; apps/web/src/features/editor/PublishPanel.tsx.

**Interfaces:** Consumes: projekt UI z zadania 1 (panel publikacji, widok wydruku QR). `PublishService.PublishAsync(Guid buildingId,long expectedVersion,ClaimsPrincipal actor,CancellationToken ct): Task<PublishResult>`; Published(revisionId,number,draftVersion) | Conflict | Invalid(issues) | NotFound. Publiczne API udostępnia GET /api/public/buildings/{id}/current jako pełny BuildingPackageV1 oraz niezmienne assety pod URL wskazanymi w pakiecie. MarkerId jest niezależny od rewizji; mapping jest w snapshot publicMarkers. Generator QRCoder tworzy URL /b/{buildingId}/q/{markerId}, bez revisionId. Nie ma osobnego manifestu, publicznego endpointu rewizji ani resolvera QR.

- [ ] Testy HTTP: publikacja v1, zmiana draftu i markerów nie zmieniają current; publikacja v2 zmienia cały pakiet current i jego ETag. Snapshot v1 w bazie pozostaje niezmieniony, a URL jego assetów nadal działa. Równoległy odczyt/publikacja zwraca kompletną v1 albo v2, bez mieszania ich elementów. Dwa równoczesne publish z tym samym expectedVersion nie powodują podwójnego numeru ani częściowej publikacji. Nieosiągalny cel bez unavailableReason blokuje publikację. Brak override jest dozwolony; dodany override bez treści pl daje błąd pola.
- [ ] Dodaj testy: asset nieobecny w żadnej publikacji=404 anonimowo; marker roboczy nie występuje w current; zmiana mapowania i dezaktywacja wpływają na publicMarkers dopiero po publikacji; rename nie zmienia QR. Current zawiera mapping i graf z tego samego snapshotu, nie z roboczej tabeli markerów. Jeśli If-None-Match pasuje do bieżącej rewizji, odpowiedź=304, po publikacji innej rewizji=200 z nowym pełnym pakietem. Current ma rewalidację, assety immutable. Publiczne endpointy mają limit żądań per IP chroniący przed atakiem kosztowym; nieprawidłowe identyfikatory dają 404 bez ujawniania, czy budynek istnieje w innej organizacji.
- [ ] Sprawdź, że podkład zastąpiony w drafcie nowym assetem nadal działa pod URL wskazanym w starszej publikacji, a dezaktywacja QrMarker (IsActive=false) usuwa mapping publiczny dopiero po publikacji nowego current. (Soft delete odłożony — rozdział 13 projektu technicznego.)
- [ ] Sprawdź, że udana publikacja ustawia Building.UpdatedBy i BuildingRevision.PublishedBy na Id publikującej osoby oraz aktualizuje UpdatedAt bez zmiany CreatedBy/CreatedAt; autorzy nie są ujawniani w publicznym pakiecie.
- [ ] Uruchom `dotnet test --filter "FullyQualifiedName~PublishingTests|FullyQualifiedName~PublicAssetTests|FullyQualifiedName~QrTests"`; potwierdź RED.
- [ ] Zaimplementuj walidację publikacji, BFS osiągalności, transakcję z blokadą Building, atomowym revision pointer i zwiększeniem DraftVersion, tak aby konkurencyjne expectedVersion zostało odrzucone. Wygeneruj publiczny snapshot przez jawne mapowanie DTO; nie serializuj encji EF. Dodaj current z ETag, kontrolowany odczyt assetów i chronione generowanie QR oraz widok wydruku z czytelną nazwą lokalizacji. Edytor przyjmuje nowy draftVersion z odpowiedzi publikacji.
- [ ] Dodaj PublishPanel zgodny z projektem UI, z listą problemów i potwierdzeniem, że autorka sprawdziła trasy. Powtórz testy HTTP i build; GREEN. Ręcznie porównaj zeskanowany URL z oczekiwanym markerId.
- [ ] PR: `feat: publish immutable building revisions and QR markers` (audyt bezpieczeństwa ze szczególnym uwzględnieniem publicznego API i wycieku danych roboczych).

## Task 9: Publiczna nawigacja pacjenta

**Files:** Create: apps/web/src/app/router.ts; features/navigation/BuildingPage.tsx, QrEntryPage.tsx, RouteView.tsx, routeSelection.ts, publicApi.ts; tests/e2e/patient-navigation.spec.ts, tests/e2e/patient-accessibility.spec.ts; features/navigation/__tests__/routeSelection.test.ts.

**Interfaces:** Consumes: zatwierdzony projekt UI z zadania 1 (ekrany pacjenta, specyfikacja dostępności, zasady treści). `loadPublishedBuilding(buildingId:string): Promise<BuildingPackageV1>` pobiera current zwykłym fetch (domyślny tryb cache); rewalidację ETag/304 wykonuje cache HTTP przeglądarki, a funkcja zawsze zwraca pełny, zwalidowany pakiet. Bez własnego magazynu {etag,package} i ręcznego If-None-Match. Zmianę publikacji wykrywa porównanie revisionId z poprzednim pakietem. `findMarkerStart(pkg:BuildingPackageV1,markerId:string): string|null` odczytuje nodeId wyłącznie z pkg.publicMarkers. `reconcileSelection(pkg:BuildingPackageV1,previous:RouteSelection|null,startNodeId:string,source:StartSource): RouteSelection`. StartSource = {kind:'qr',markerId:string} | {kind:'manual'}. RouteSelection = {buildingId,startNodeId,destinationId:string|null,mode,source}. QrEntryPage pobiera buildingId i markerId z URL /b/:buildingId/q/:markerId. Dane z API są unknown do chwili walidacji. Żaden publiczny ekran nie inicjuje Identity.

- [ ] Testy: wejście QR wybiera właściwy start; nowy QR w tym samym budynku zachowuje istniejący cel, w innym usuwa; nieistniejący cel po nowej rewizji jest czyszczony. Brak markerId i marker wycofany pokazują wybór początku bez zachowania starej pozycji. Błąd sieci nie pokazuje fałszywej aktualności.
- [ ] Dodaj test zmiany publikacji: odpowiedź current v1 zawiera start A dla markera; kolejna odpowiedź current v2 zawiera start B i graf v2. Klient zmienia start na B, nawet jeśli A nadal istnieje. Przy tym samym revisionId zachowuje wybory bez zmian; nie miesza mapowania z innym grafem. Po publikacji dezaktywacji czyści start zamiast użyć A z pamięci. Marker z innego budynku nie daje poprawnego startu.
- [ ] Uruchom testy routeSelection; RED. Dodaj scenariusz E2E wyświetlający listę kroków i mapę po QR, bez konta i bez wywołania /api/auth/me.
- [ ] Testy dostępności ścieżki pacjenta (patient-accessibility.spec.ts): axe-core bez naruszeń AA na każdym ekranie przepływu; kontrast tekstu instrukcji ≥ 7:1 sprawdzany na tokenach; przy 200% powiększenia tekstu i szerokości 320 px brak poziomego przewijania i ucinania treści; kompletny przepływ QR → cel → trasa wykonalny wyłącznie klawiaturą; zmiana kroku jest ogłaszana przez region aria-live; trasa jest w pełni zrozumiała bez mapy.
- [ ] Zaimplementuj ekrany zgodnie z projektem UI: wybór budynku/startu/celu, wyszukiwanie nazw i aliasów z uwzględnieniem polskich nazw, zmianę trybu i segmenty pięter. Mapa korzysta z tego samego adaptera współrzędnych; część edytora jest lazy-loaded i nie trafia do początkowej ścieżki pacjenta.
- [ ] Zaimplementuj rewalidację current przed nową trasą i odczyt punktu QR z publicMarkers otrzymanego pakietu; następnie obsługę noRoute/alreadyAtDestination i braków sieci oraz datę publikacji. revisionId służy do identyfikacji danych, nie wyboru endpointu przez frontend. Cel w sessionStorage jest tylko preferencją, nigdy lokalizacją. Nowy pakiet zastępuje poprzedni w całości i wymaga ponownej walidacji wyborów.
- [ ] `npm run test:unit`, `npm run test:e2e -- patient-navigation.spec.ts` i `npm run test:e2e -- patient-accessibility.spec.ts`; GREEN. Ręcznie przejdź przepływ z VoiceOver (iPhone) i TalkBack (Android); problemy zapisz w PR i napraw przed uruchomieniem.
- [ ] PR: `feat: guide patients from QR to destination` (audyt bezpieczeństwa i sekcja Accessibility w PR).

## Task 10: Gotowość do języków i pełny przepływ jakości

**Files:** Create: apps/web/src/app/i18n.ts, app/formatDateTime.ts, app/__tests__/formatDateTime.test.ts, locales/pl/navigation.json, locales/en-test/navigation.json; tests/e2e/language-accessibility.spec.ts; packages/navigation/tests/localization.test.ts. Modify: ekrany i formularze zawierające teksty interfejsu, bez zmian modelu grafu.

**Interfaces:** `resolveText(text:LocalizedText,locale:string): string` wybiera niepuste locale, potem pl; eksport w navigation. UI używa i18next, formatowania Intl i kluczy komunikatów błędów; teksty z danych są wyświetlane jako tekst, bez HTML. Dostępne języki publiczne podczas pilotażu: ['pl']; en-test tylko w testowym środowisku. Kolejne języki po pilotażu: en, ru, uk.

Formatter dat: `formatInstant(instant:string,locale:string): string`, oparty na Intl.DateTimeFormat w strefie urządzenia, z rozpoznawalnym oznaczeniem strefy wyświetlania. Nie pobiera strefy z budynku. Źródłowy tekst chwili nie jest zastępowany wartością po konwersji JS Date.

- [ ] Testy: brak en nazwy celu i dodanego override daje pl; automatyczne instrukcje używają tłumaczonych szablonów z parametrami; nazwa z polskiego oznakowania nadal dostępna; zmiana locale zachowuje start/cel/mode; brak tłumaczenia nie wyświetla klucza; dłuższe teksty nie zasłaniają mapy i przycisków przy 320 px i powiększeniu 200%; atrybut `lang` dokumentu odpowiada aktywnemu językowi (czytniki ekranu).
- [ ] Dodaj testy dat przed implementacją formattera: przy emulowanej strefie urządzenia Europe/Warsaw 2026-01-15T12:00:00Z daje 13:00, a 2026-07-15T12:00:00Z daje 14:00. Przy urządzeniu w UTC obie godziny to 12:00. Zmienia się prezentacja, nie chwila. Użyj formatToParts w asercjach, bez zależności od interpunkcji locale. Zmiana języka nie zmienia chwili ani strefy urządzenia. Wynik RED, implementacja formatInstant, ponowne testy GREEN; timestamp źródłowy pozostaje niezmieniony.
- [ ] Uruchom `npm run test:unit --workspace @navilo/navigation -- localization.test.ts`; RED dla brakującej implementacji.
- [ ] Wydziel teksty publiczne i administracyjne; dodaj resolveText i testową paczkę angielską. Wyszukiwanie obejmuje locale i polskie nazwy. Przełącznik ukryty przy jednym opublikowanym języku. Nie publikuj niezweryfikowanych tekstów testowych jako języka produktu. Sprawdź wyświetlanie cyrylicy w wybranym kroju pisma na danych testowych.
- [ ] `npm run test:e2e -- language-accessibility.spec.ts`, testy jednostkowe, kontrola klawiatury i odczyt podstawowego przepływu czytnikiem ekranu; GREEN lub jawnie zapisane problemy do naprawy przed uruchomieniem.
- [ ] PR: `feat: prepare navigation and editor for translations` (audyt bezpieczeństwa).

## Task 11: Wdrożenie Railway, domena i odtworzenie

**Files:** Create: railway.toml; docs/operations/deployment.md, backup-restore.md, incident-bots.md; tests/Navilo.Api.Tests/DeploymentConfigurationTests.cs. Modify: Dockerfile z zadania 3, Program.cs, .github/workflows/security.yml i konfiguracja środowiskowa bez sekretów.

**Interfaces:** Runtime: PORT, ConnectionStrings__Navilo, PublicBaseUrl oraz źródło adresu IP klienta (nagłówek brzegu Railway). /health/live=200 procesu, /health/ready=200 gotowej aplikacji i bazy albo 503. Produkcyjne endpointy zawsze HTTPS. Bez wolumenu aplikacji i bez dostawcy poczty w pilotażu.

- [ ] Testy konfiguracji: brak produkcyjnego connection string nie uruchamia aplikacji w trybie gotowym; /api/unknown nie zwraca HTML SPA; prywatne pliki nie są udostępniane z wwwroot; cookie ma Secure/HttpOnly/SameSite=Strict, klucze Data Protection przetrwają restart; wyłączenie MFA w konfiguracji produkcyjnej blokuje start.
- [ ] Uruchom `dotnet test --filter FullyQualifiedName~DeploymentConfigurationTests`; RED. Przygotuj wieloetapowy build Node/.NET i cache dla fingerprintowanych plików; index.html rewalidowany. CI uruchamia komplet testów, build, Trivy i sprawdzenie braku różnic wygenerowanego kontraktu.
- [ ] Lokalnie: `docker compose up -d`, `docker build -t navilo:pilot .`; odpal z migracją i skonfigurowanym portem, sprawdź oba health endpointy, wyświetlenie wgranego podkładu oraz restart sesji. Sekrety przekazuj poza repozytorium.
- [ ] Logi i sesja PostgreSQL domyślnie używają UTC. Nie dodawaj konfiguracji stref budynków ani mechanizmów harmonogramów.
- [ ] Po przeglądzie konfiguracji i autoryzacji uruchom oddzielny projekt Navilo na Railway z PostgreSQL ≥ 16 (bez wolumenu aplikacji) i prywatnym połączeniem do bazy. Nie zmieniaj ustawień istniejącej aplikacji użytkowniczki ani jej limitów workspace bez uzgodnienia. Sam wybór Railway nie jest zgodą na dowolne nowe wydatki ponad 100 zł.
- [ ] Ochrona brzegowa bez Cloudflare (decyzja autorki z 30 listopada 2026 r.): korzystamy z domyślnej ochrony DDoS Railway. Ustal empirycznie na wdrożeniu, który nagłówek brzegu Railway niesie adres klienta, skonfiguruj ClientIpResolver i dodaj test na wdrożeniu testowym: żądanie z podrobionym X-Forwarded-For/X-Real-IP nie zmienia adresu widzianego przez rate limiter. Ustaw alert kosztowy w Railway.
- [ ] Domena autorki w OVH: rekord DNS kierujący adres aplikacji na domenę własną usługi Railway (zmianę w OVH wykonuje autorka lub agent po jej potwierdzeniu), certyfikat TLS wystawiony przez Railway, włączone DNSSEC i blokada transferu domeny, logowanie dwuskładnikowe na koncie OVH (autorka). Domena techniczna Railway nie jest publikowana w QR.
- [ ] Procedura awaryjna docs/operations/incident-bots.md: kiedy włączyć „Under Attack Mode” Railway (zalew botów, nagły wzrost kosztów) i jak go wyłączyć; plan awaryjny wstawienia Cloudflare (plan darmowy) przed Railway — przeniesienie DNS z OVH z zachowaniem istniejących rekordów, sekretny nagłówek pochodzenia, adres klienta z `CF-Connecting-IP`, reguły WAF i limity. Cloudflare nie jest wdrażany w pilotażu bez decyzji autorki.
- [ ] Skan dynamiczny OWASP ZAP (baseline) wdrożenia testowego w workflow security; znaleziska wysokie blokują wydanie.
- [ ] Włącz codzienne kopie bazy (obejmują mapy), zaplanuj eksport pg_dump poza projekt i odtwórz do oddzielnej bazy; sprawdź publikację, podkłady i QR. Sprawdź polecenie operatora zmiany hasła na produkcji, bez ujawniania hasła w logach i historii poleceń.
- [ ] Zbieraj zużycie przez 7 dni i czas wejścia po QR; zapisz projekcję pełnego miesiąca i wydatki dodatkowe (odnowienie domeny). Nie zmieniaj automatycznie kosztu na proporcjonalny do liczby pacjentów. Usypianie dopiero po pomiarze zachowania.
- [ ] PR: `ops: deploy pilot with custom domain and verified backups` (audyt bezpieczeństwa konfiguracji produkcyjnej).

## Task 12: Dane budynku i odbiór w szpitalu

**Files:** Create: docs/pilot/README.md (wyłącznie zanonimizowane podsumowanie: liczby tras, wyniki testów bez nazw miejsc); docs/operations/pilot-checklist.md. Pełne zapisy przygotowania map, rejestr sprawdzonych tras z rzeczywistymi nazwami i wyniki testów z użytkownikami autorka prowadzi poza publicznym repozytorium (prywatna lokalizacja wybrana przez autorkę). Rzeczywiste plany źródłowe i niepubliczne dane nie trafiają do repozytorium; mapy publiczne przesyłamy przez panel. Konkretny wykaz oddziałów, poradni i punktów powstaje po otrzymaniu danych.

**Interfaces:** Consumes: gotowy edytor, publikacja i publiczna aplikacja. Produces: zweryfikowana publikacja kondygnacji objętych pilotażem, rejestr sprawdzonych tras i gotowość do uruchomienia. Brak zatwierdzonego wejścia na oddział lub do poradni jest brakiem danych, nie zadaniem do odgadnięcia przez agenta.

- [ ] Przed masowym opracowaniem przygotuj jeden uproszczony podkład, skalę i rzeczywisty odcinek. Otrzymane plany są wektorowymi PDF-ami; sprawdź, czy przedstawiają stan obecny, i oceń półautomatyczne wyodrębnienie ścian z warstw wektorowych zamiast ręcznego przerysowania. Sprawdź czytelność na telefonie, jakość automatycznych instrukcji i czas przygotowania nazw oraz wyjątkowych wskazówek. Nie opisuj ręcznie wszystkich krawędzi. Jeśli obróbka nie mieści się w budżecie, zgłoś to przed powielaniem na kolejne piętra.
- [ ] Ustal i zapisz nazwy kondygnacji, listę oddziałów i poradni, wejścia do szpitala, główny start, punkty QR, rzeczywiście obsługiwane przystanki wind, schody i pochylnie między blokami o różnych poziomach oraz dostęp publiczny. Użyj wspólnego rysunku tylko tam, gdzie odpowiada rzeczywistości.
- [ ] Wprowadź dane wszystkich pięter objętych pilotażem w edytorze, przejdź każdą trasę od wejścia do opublikowanego celu i sprawdź jej warianty. Zaznacz sprawdzenie przez autorkę w rejestrze. Wyjątki noRoute są jawne, nie ukryte.
- [ ] Na fizycznym Androidzie i iPhonie sprawdź pierwszy QR, drugi QR, ręczny start, zmianę piętra/trybu, nieaktywny QR, brak internetu, długie nazwy, powiększony tekst systemowy i czytnik ekranu. Zapisz urządzenia, warunki i wyniki, w tym pomiar 5 s / 9 z 10 otwarć i 500 ms dla dużego grafu jako proponowane cele, wymagające zatwierdzenia.
- [ ] Pięć osób nieznających testowych tras wykonuje po dwa zadania; co najmniej jedna osoba z obniżoną ostrością wzroku, jeśli to możliwe. Propozycja progu: 8/10 bez pytania o drogę, zero niedozwolonych przejść. Wynik negatywny powoduje poprawkę i powtórkę odpowiednich scenariuszy, nie zmianę zapisu wyniku.
- [ ] Przed drukiem ustal stały adres aplikacji w domenie autorki; zeskanuj każdy kod, sprawdź nazwę fizycznej lokalizacji i zamontuj w miejscach startu/odzyskiwania orientacji. QR ma czytelny opis miejsca i krótki adres tekstowy, nie tylko sam wzór.
- [ ] Wykonaj checklistę odbioru: wszystkie kondygnacje pilotażu, działające cele, backend bez publicznej rejestracji, brak wycieku draftów/źródeł, MFA wymagane dla wszystkich kont administratorów, limity aktywne, DNSSEC i blokada transferu domeny, backup i odtworzenie, koszt, kontakt do autorki i procedura aktualizacji w kilka dni.
- [ ] Uruchom pilotaż w terminie ustalonym przez autorkę, po akceptacji tras. Krótko zapisz datę, numer publikacji i otwarte ograniczenia. Rozbudowa funkcji po zakończeniu przygotowania danych wymaga oceny wpływu na termin, nie jest automatyczna.

## Kolejność etapów i budżet autorki

Daty są nieaktualne; obowiązuje kolejność. Budżet autorki to około 6 godzin tygodniowo i obejmuje przegląd pracy AI, decyzje, dane, spacery testowe i merge PR.

| Etap | Zadania | Sprawdzalny wynik |
|---|---|---|
| 1. Projekt i fundamenty | 1, 2 (równolegle) | Zatwierdzony projekt UI i prototyp; repozytorium, GitHub Project, CI i skany bezpieczeństwa działają |
| 2. Rdzeń | 3, 4 | Kontrakt, szkielet z zabezpieczeniami, silnik tras na danych testowych |
| 3. Edycja danych | 5, 6 | Logowanie, trwały zapis, edytor jednego piętra |
| 4. Trasa end-to-end | 7, 8, 9 | Połączenia między piętrami i punkt decyzyjny autorki po zadaniu 7; publikacja, QR, nawigacja pacjenta z testami dostępności |
| 5. Wdrożenie | 11 (może zacząć się równolegle z etapem 4) | Railway z własną domeną, backup i odtworzenie, procedura awaryjna, pomiar kosztów |
| 6. Języki i dane | 10, 12 | Gotowość do tłumaczeń; dane wszystkich pięter pilotażu |
| 7. Odbiór | 12 | Testy z użytkownikami i na telefonach, montaż QR, uruchomienie |

Potrzebne są dwa wczesne sprawdziany: czas uproszczenia pierwszego planu i czas opisania jednej trasy. Punkt decyzyjny autorki po zadaniu 7 rozstrzyga, czy kontynuujemy według planu, czy ustalamy dodatkową pomoc, zmianę terminu lub uzgodnioną zmianę zakresu. Nie rezygnujemy automatycznie z żadnego piętra.

## Kontrola pokrycia i przegląd własny planu

Po przeglądzie architektury 29 października 2026 r.: soft delete, reset hasła przez e-mail, SMTP i role odłożone; duplikowanie piętra w zadaniu 7; podkłady w PostgreSQL (zadania 6 i 11). Po uwagach z 30 listopada 2026 r.: projekt UI jako zadanie 1, repozytorium, CI, GitHub Projects i audyt bezpieczeństwa jako zadanie 2, ochrona przed botami i włamaniami w zadaniach 3, 5, 8 i 11, dostępność dla osób niedowidzących w zadaniach 1, 6, 7, 9, 10 i 12, .NET 11, snake_case i kod po angielsku jako ograniczenia globalne, daty usunięte.

- Projekt interfejsu przed implementacją: 1; implementacja zgodna z projektem: 5–10.
- Proces PR, CI, audyt bezpieczeństwa i śledzenie w GitHub Projects: 2 oraz każde zadanie.
- Ochrona przed botami i włamaniami: 3 (nagłówki, CSP, rate limiting), 5 (logowanie, MFA, lockout), 8 (publiczne API), 11 (ochrona brzegowa Railway, domena, ZAP, procedura awaryjna).
- Dostęp do aplikacji bez logowania, ręczny wybór startu, cel, wariant i instrukcje: 4, 9, 12.
- Edytor, podkłady, korekty, połączenia pionowe i podgląd: 5–7.
- Publikacja, QR, aktualność i prywatność danych roboczych: 8–9.
- Organizacje, Identity, wyłączona rejestracja i przyszłe Google: 5, 11. Google nie jest implementowane.
- Wielojęzyczność i dostępność interfejsu: 1, 9–10, 12.
- UTC, format dat API, audyt i prezentacja w strefie urządzenia: 3, 5, 10, 11. Konfiguracja stref budynków, godziny otwarcia i harmonogramy są wyłączone z bieżących prac.
- Nazewnictwo snake_case: 5. Język kodu: wszystkie zadania, zapisany w CONTRIBUTING.md (2).
- Railway, domena, 100 zł, trwałość i odtworzenie: 11.
- Kondygnacje pilotażu, akceptacja autorki i testy: 12.
- Offline, pozycjonowanie i kioski zachowują granice modułów, ale nie mają zadań implementacyjnych w pilotażu. AR wykluczone.

Projekt techniczny i plan są zaakceptowane, wraz ze zmianami po przeglądzie architektury; zmiany z 30 listopada 2026 r., w tym poprawki po niezależnym przeglądzie gotowości i rezygnacja z Cloudflare na rzecz ochrony Railway z logowaniem dwuskładnikowym, zostały zaakceptowane przez autorkę 30 listopada 2026 r. Przy rozpoczęciu realizacji należy sprawdzić aktualne wersje narzędzi. Rekomendowany sposób wykonania: bezpośrednia implementacja małymi przyrostami z audytem bezpieczeństwa i niezależnym przeglądem przed każdym PR; nie uruchamiać całego wieloagentowego procesu na zapas.

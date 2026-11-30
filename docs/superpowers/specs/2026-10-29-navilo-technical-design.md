# Navilo — projekt techniczny pilotażu

Data: 29 października 2026 r.
Status: zaakceptowany przez użytkowniczkę 29 października 2026 r. Dokument stanowi podstawę planu implementacji. Szczegóły jawnie odłożone na etap implementacji lub przyszłe funkcje zachowują ten status.
Wymagania: [PRD v1.0](2026-10-29-navilo-design.md).
Cel: pilotaż obejmujący siedem kondygnacji (zakres budynku do potwierdzenia na podstawie kompletu planów), około 6 godzin czasu autorki tygodniowo i wsparcie agentów. Termin uruchomienia: do ustalenia — daty z wcześniejszych wersji są nieaktualne (30 listopada 2026 r.). Hosting: Railway z własną domeną autorki (OVH), budżet 100 zł miesięcznie.

## 1. Wybory uzupełniające

| Obszar | Propozycja |
|---|---|
| API i host aplikacji | .NET 11 (SDK 11.0.100, STS do listopada 2028 r.), ASP.NET Core 11, EF Core 11, Npgsql EF Core 11 (wymaga PostgreSQL ≥ 16) |
| Frontend | React, TypeScript strict, Vite, React Router, TanStack Query |
| Mapa | Leaflet 1.9.4; bezpośredni adapter w komponencie React, bez dodatkowej biblioteki opakowującej |
| Silnik tras | Osobny pakiet TypeScript; Dijkstra, bez zależności od React i API |
| Języki | i18next i react-i18next dla interfejsu; szablony instrukcji jako katalogi komunikatów w pakiecie navigation; pl, później en, ru i uk |
| Testy | xUnit i integracje z prawdziwym PostgreSQL w Dockerze; Vitest dla TypeScript; Playwright dla przepływów przeglądarkowych |
| Budowanie frontendu | Node.js 24 LTS, npm i pojedynczy package-lock.json w repozytorium |
| Uruchomienie | Jeden kontener aplikacji i jeden PostgreSQL ≥ 16; podkłady w bazie, bez wolumenu aplikacji; ochrona DDoS brzegu Railway |
| Nazewnictwo bazy | snake_case dla tabel, kolumn, kluczy, indeksów i ograniczeń (rozdział 17) |
| Kod | Angielski: kod, identyfikatory, testy, commity, PR, logi; komentarze tylko niezbędne, po angielsku (rozdział 17) |
| Proces i CI | GitHub (repozytorium, Projects, Actions); PR do `main` z CI i audytem bezpieczeństwa (rozdział 14) |
| Bezpieczeństwo | Ochrona DDoS Railway, ASP.NET Core RateLimiter, lockout i MFA (TOTP) administratorów, nagłówki i CSP, skany gitleaks, zależności, SAST, Trivy, OWASP ZAP (rozdział 14) |
| Dostępność | WCAG 2.2 AA, dla ścieżki pacjenta wymagania rozszerzone; axe-core w Playwright (rozdział 16) |

Wersje poprawek oraz pozostałych pakietów należy sprawdzić i przypiąć podczas tworzenia projektu. Pliki lock i global.json stają się obowiązującym zestawem; nie używać pływających wersji latest w produkcji. PostgreSQL: ta sama wspierana wersja główna lokalnie i na Railway, ustalona przy pierwszym wdrożeniu na podstawie dostępnego obrazu. Nie potrzebujemy PostGIS, Redis, osobnego produkcyjnego serwera Node ani frameworka SSR do pilotażu. Aspire nie jest częścią początkowego środowiska; można je dodać później, gdy pojawi się konkretna potrzeba diagnostyczna.

## 2. Podział aplikacji

Jedno repozytorium. Jeden projekt wykonywalny .NET, z katalogami funkcjonalnymi Identity, Buildings, Assets, Publishing i Public. Bez mikroserwisów i obowiązkowego stosu mediatorów/repozytoriów nad EF Core.

React ma dwie części: publiczne trasy /b/:buildingId i /b/:buildingId/q/:markerId oraz ładowaną osobno część /admin. QR zawiera buildingId, aby otwarcie nie wymagało osobnego resolvera budynku. Zbudowane zasoby udostępnia .NET pod tym samym origin co API. Ułatwia to sesję administracyjną i eliminuje potrzebę konfiguracji CORS w produkcji. Lokalnie Vite przekazuje /api do .NET.

Ustalony sposób lokalnej pracy: .NET uruchamiany z IDE, Vite jako proces developerski, a PostgreSQL przez compose.yaml. Nie budujemy pełnego zestawu kontenerów do codziennego programowania. Produkcyjny Dockerfile przygotowujemy przy szkielecie aplikacji, a próbne wdrożenie Railway wcześnie, aby wykryć różnice środowiskowe. Nie oznacza to zgody na tworzenie usług bez przeglądu konfiguracji i kosztów.

Podstawy diagnostyki od pierwszego etapu: ILogger z nazwanymi polami, jednoliniowy JSON w produkcji, TraceId i identyfikator żądania, centralna obsługa wyjątków i czasy zapisu/publikacji. Identyfikator diagnostyczny jest zwracany przy błędzie API; logi nie zawierają haseł, reset tokenów, treści planów ani historii wyboru tras pacjentów. Nie uruchamiamy na start dashboardu Aspire, eksportera OTLP ani dodatkowego magazynu telemetrii. Późniejsze dołączenie OpenTelemetry i dashboardu nie wymaga zmiany kontraktu funkcji biznesowych. Czasy obliczeń w przeglądarce są mierzone lokalnie w testach, a nie utożsamiane z czasem backendu.

Pakiety TypeScript:

- packages/navigation: funkcje tras i budowania instrukcji, bez operacji sieciowych;
- packages/contracts: typy DTO generowane z OpenAPI backendu, bez zależności od React;
- apps/web: ekrany pacjenta, edytor, adapter Leaflet i komunikacja z API.

Pacjent pobiera aktualny opublikowany pakiet budynku; wybór celu i zmiana wariantu nie wymagają ponownego wywołania backendu. To nie jest jeszcze tryb offline: pierwsze wejście, zasoby aplikacji i mapy wymagają internetu. Nie wdrażamy service workera w pilotażu.

## 3. Dane robocze i opublikowane

### Tabele relacyjne

- Organization(Id, Name, AuditFields).
- OrganizationMember(OrganizationId, UserId, AuditFields). W pilotażu jedna rola: każdy członek może edytować i publikować budynki swojej organizacji; członkostwem zarządza operator poleceniem CLI. Rozróżnienie ról (np. Owner/Editor) dodamy, gdy pojawi się druga osoba z innym zakresem uprawnień.
- ApplicationUser rozszerzający ASP.NET Core Identity z AuditFields; użytkownik ma stabilne Id niezależne od adresu e-mail i ewentualnego późniejszego logowania Google. Tabele techniczne Identity są omówione poniżej.
- Building(Id, OrganizationId, Name, DraftVersion, DraftJson, CurrentRevisionId, AuditFields).
- BuildingRevision(Id, BuildingId, Number, SchemaVersion, PayloadJson, PublishedAt, PublishedBy, CreatedAt, CreatedBy). Unikalne (BuildingId, Number); rekord niezmienny.
- MapAsset(Id, BuildingId, ContentType, ByteLength, PixelWidth, PixelHeight, Sha256, AuditFields).
- MapAssetContent(MapAssetId, Content bytea). Osobna tabela, aby listy i metadane assetów nie wczytywały bajtów obrazu; rekord niezmienny, tworzony w tej samej transakcji co MapAsset.
- QrMarker(Id, BuildingId, NodeId, IsActive, AuditFields). Id jest UUID v7, nie jest sekretem ani uprawnieniem.

AuditFields oznacza rzeczywiste kolumny CreatedAt, CreatedBy, UpdatedAt, UpdatedBy, a nie osobną kolumnę JSON ani wymóg wspólnej klasy bazowej wszystkich encji. Wspólne ustawianie opiera się na interfejsie IAuditableEntity i mechanizmie EF Core. Użytkowniczka rozszerzyła wymaganie audytu na wszystkie odpowiednie dane, nie tylko Building.

CreatedBy i UpdatedBy przechowują stabilne Id użytkownika Identity, nie adres e-mail ani nazwę wyświetlaną. Przy tworzeniu budynku oba pola wskazują jego autora. Po udanej zmianie danych roboczych lub publikacji UpdatedBy i UpdatedAt wskazują osobę oraz czas tej operacji; CreatedBy i CreatedAt pozostają niezmienne. Metadane ustawia backend na podstawie uwierzytelnionego użytkownika i czasu UTC, nie z wartości przesłanych w formularzu. Operacja odrzucona przez walidację, brak uprawnień lub konflikt wersji nie zmienia metadanych. To informacja o utworzeniu i ostatniej zmianie, nie pełny dziennik audytowy. Pola autorów nie trafiają do publicznego pakietu budynku.

Te same zasady obowiązują Organization, OrganizationMember, ApplicationUser, MapAsset i QrMarker. Metadane są ustawiane przez SaveChangesInterceptor korzystający z bieżącego aktora i zegara UTC. Bezpośrednie ExecuteUpdate/ExecuteDelete i SQL nie przechodzą przez ten mechanizm: atomowe zapisy draftu/publikacji muszą jawnie ustawić audyt w tej samej transakcji. Operacje techniczne bez użytkownika mogą mieć null w By, z jawnym kontekstem operacji systemowej; nie przypisujemy ich przypadkowej osobie. Tworzenie konta przez operatora wskazuje operatora, a pierwsze konto bootstrap może nie mieć istniejącego autora. FK autorów nie ma kaskady kasującej dane biznesowe.

BuildingRevision jest append-only: wystarczą CreatedAt/CreatedBy i biznesowe PublishedAt/PublishedBy. Przy obecnej natychmiastowej publikacji autor utworzenia i publikacji jest ten sam, ale znaczenie pól pozostaje rozdzielone. Nie dodajemy pozornych aktualizacji niezmiennego snapshotu. Tabele tokenów, logowań zewnętrznych i kluczy Data Protection zachowują semantykę bibliotek; nie dopisujemy im automatycznie całego zestawu kolumn audytu.

### Daty i czas — zakres pilotażu

CreatedAt, UpdatedAt, PublishedAt i ewentualne DeletedAt reprezentują chwile zdarzeń. W .NET mają typ DateTimeOffset z Offset=0, w PostgreSQL timestamptz(6), a API przekazuje je jako RFC 3339 w UTC, np. 2026-10-29T12:34:56Z. Nie zapisujemy lokalnego czasu serwera. Nie dodajemy TimeZoneId do budynku, grafu ani publikacji; konfiguracja stref budynków, godziny otwarcia i harmonogramy nie należą do bieżącego zakresu.

Backend pobiera czas przez wstrzykiwany TimeProvider.GetUtcNow(). Jedna operacja używa jednej chwili dla powiązanych metadanych, z precyzją mikrosekund zgodną z PostgreSQL. Testy korzystają z FakeTimeProvider. Czasy operacji mierzymy przez Stopwatch lub monotoniczne znaczniki TimeProvider. Współbieżność rozstrzygają wersje, nie timestampy ani UUID v7.

Npgsql otrzymuje DateTimeOffset wyłącznie po normalizacji do UTC. Nie włączamy legacy timestamp behavior. Gdy biblioteka wymaga DateTime, zachowujemy DateTimeKind.Utc. API odrzuca chwile bez Z lub offsetu; wejście z offsetem normalizuje do UTC. Audyt ustawia serwer, a brak opcjonalnej chwili to null. Serializer zwraca UTC z Z i maksymalnie sześcioma cyframi części ułamkowej. OpenAPI opisuje chwile jako string/date-time. Innych rodzajów dat nie dodajemy do modelu na zapas.

Frontend ma wspólny formatter Intl.DateTimeFormat: używa języka interfejsu oraz strefy urządzenia i pozwala rozpoznać strefę wyświetlania. Nie ma pola ustawień strefy. Język nie wpływa na interpretację chwili. Oryginalny timestamp z API jest zachowany; JavaScript Date służy do wyświetlania, nie do zastępowania wartości audytu ani tokenu wersji.

Logi, kontener i sesje bazy domyślnie używają UTC, ale poprawność zapisu nie zależy od strefy hosta ani urządzenia. W pilotażu testy obejmują kontrakt JSON chwil (normalizacja offsetu, odrzucenie chwili bez strefy) i formatter wyświetlania w przeglądarce. Macierz testów backendu w różnych strefach hosta i sesji bazy oraz testy precyzji mikrosekund są odłożone; zasady powyżej nadal obowiązują. Nie budujemy teraz mechanizmów planowania zdarzeń ani rozstrzygania lokalnych godzin harmonogramu.

### Zasady soft delete — odłożone na czas po pilotażu

Decyzja z 29 października 2026 r.: soft delete nie jest implementowany w pilotażu. Panel i narzędzia operatora nie usuwają Organization, OrganizationMember, ApplicationUser, Building, MapAsset ani QrMarker; marker wyłącza się przez IsActive, a nieużywany podkład po prostu przestaje być wskazywany w drafcie. Zablokowanie konta w pilotażu odbywa się standardowym mechanizmem lockout Identity poleceniem operatora. Kolumny IsDeleted/DeletedAt/DeletedBy można dodać późniejszą migracją bez zmiany publicznego kontraktu. Poniższe zasady opisują docelowy model i obowiązują od chwili wdrożenia soft delete; nie są wymaganiem pilotażu.

Docelowo dane biznesowe usuwamy logicznie, ale nie wszystkie tabele mają ten sam cykl życia. Dla Organization, OrganizationMember, Building, MapAsset i QrMarker stosujemy IsDeleted, DeletedAt, DeletedBy obok audytu. Usunięcie ustawia też UpdatedAt/UpdatedBy. Przywrócenie zachowuje Id i Created*, czyści Deleted* i ustawia Updated*. To nie przechowuje historii wielokrotnego usuwania; pełny dziennik zmian jest osobną funkcją.

Zasady szczególne:

- Usunięcie Building lub Organization wyłącza nowe publiczne odczyty powiązanego budynku, wszystkich jego rewizji i assetów oraz edycję. Nie kaskadujemy fizycznych DELETE; dane dzieci pozostają zachowane. Przywrócenie rodzica nie przywraca niezależnie usuniętych dzieci.
- Usunięte członkostwo nie daje żadnych uprawnień, również przy istniejącej sesji. Unikalne (OrganizationId, UserId) zostaje zachowane; ponowne nadanie członkostwa przywraca istniejący rekord zamiast tworzenia duplikatu.
- Konto ApplicationUser podlega soft delete, z jawnym zablokowaniem logowania i resetu hasła oraz odrzucaniem istniejących sesji tego konta; sam filtr EF nie wystarcza. Zachowujemy unikalność identyfikatorów logowania także dla usuniętych kont. Tokeny i sesje mogą być faktycznie unieważniane/usuwane zgodnie z mechanizmem Identity.
- QrMarker.IsActive i IsDeleted mają różne znaczenie: pierwsze określa używanie punktu w nawigacji, drugie archiwizację rekordu. W obu przypadkach zmiana robocza wpływa na pacjentów dopiero po publikacji snapshotu. Frontend odczytuje mapowanie wyłącznie z publicMarkers pakietu current aktywnego budynku; filtrowanie roboczego markera nie może zmienić publikacji.
- Archiwizacja MapAsset usuwa go z wyboru dla nowych podkładów, ale nie zmienia pliku i nie psuje istniejących rewizji, które go wskazują. Kontrolowany publiczny odczyt sprawdza aktywny budynek i rzeczywiste odniesienie w publikacji, a nie jedynie filtr rekordów assetów. Podkład używany przez aktywny draft musi zostać najpierw zastąpiony. Nie usuwamy plików w wyniku soft delete; purge wymaga osobnej polityki retencji i sprawdzenia referencji.
- BuildingRevision nie jest zwyczajnie edytowana ani usuwana. W pilotażu zachowujemy historyczne snapshoty; ewentualne wycofanie publikacji powinno mieć osobną semantykę i kontrolę, nie być automatycznym filtrem IsDeleted ukrywającym zależności.
- Punkty, przejścia, cele i kondygnacje w JSONB nie podlegają soft delete. Usunięcie usuwa element z zapisywanego draftu, z kontrolą zależności i bez pozostawiania błędnych referencji. Nie dodajemy im IsDeleted, DeletedAt/DeletedBy, tombstone ani kosza. Audyt zapisu jest na poziomie Building, nie na poziomie każdego elementu grafu. Opublikowane snapshoty zachowują wcześniejsze dane, ale nie gwarantują odzyskania nigdy nieopublikowanych zmian roboczych. Powiązanie z aktywnym QR nadal wymaga jawnej dezaktywacji markera przed usunięciem węzła.

Filtry EF domyślnie ukrywają usunięte dane, ale nie zastępują kontroli organizacji ani uprawnień. Odczyt i przywracanie usuniętych rekordów mogą wyłączyć tylko filtr usunięcia, zachowując kontrolę organizacji. Nie stosować ogólnego IgnoreQueryFilters bez ponownego ograniczenia dostępu. Testy obejmują wymagane relacje i odczyty projekcyjne, a nie tylko listy głównych tabel. Soft delete nie jest backupem ani polityką przechowywania danych. Techniczne rekordy tokenów, cache, migracji i wygasających sesji nie otrzymują soft delete z automatu.

Znaczenie pól Building związanych z edycją i publikacją:

- DraftVersion: rosnący numer zapisu roboczego, używany do wykrywania konfliktów edycji. Rośnie po zapisie i po publikacji, zgodnie z kontraktem w rozdziale 6. Nie jest numerem publikacji dla pacjenta.
- DraftJson: aktualna robocza zawartość grafu budynku (kondygnacje, punkty, przejścia, cele, instrukcje i ustawienia tras), zapisana w JSONB. Może zawierać nieukończone zmiany; nie jest udostępniana pacjentom. Pliki podkładów są przechowywane osobno i wskazywane przez identyfikatory.
- CurrentRevisionId: identyfikator niezmiennego rekordu BuildingRevision aktualnie opublikowanego dla pacjentów. null oznacza, że budynek nie był jeszcze opublikowany. Zapis draftu go nie zmienia; zmienia go udana publikacja. Numer publikacji znajduje się w BuildingRevision.Number.

Przykład: pacjenci korzystają z publikacji nr 3 wskazywanej przez CurrentRevisionId. Autorka zapisuje zmianę wejścia na oddział w DraftJson, co zwiększa DraftVersion z 7 do 8; pacjenci nadal widzą publikację nr 3. Publikacja zmiany tworzy nowy snapshot nr 4, przestawia CurrentRevisionId i zwiększa DraftVersion do 9. Poprzedni snapshot nr 3 pozostaje niezmieniony.

### Propozycja przechowywania grafu

Jeden dokument JSONB danych roboczych na budynek oraz niezależne, niezmienne dokumenty opublikowanych rewizji. Organizacje, uprawnienia, pliki i kody QR pozostają relacyjne. Przy siedmiu kondygnacjach upraszcza to zapis spójnego grafu i późniejszą synchronizację. Jeżeli edycja wielu osób lub wielkość grafów tego wymaga, model roboczy można później rozbić na tabele bez zmiany publicznego formatu pakietu.

Mapowanie w EF Core (decyzja z 29 października 2026 r.): DraftJson i PayloadJson są w encjach właściwościami typu string z kolumną jsonb (HasColumnType("jsonb")), a serializację i deserializację wykonuje jawnie System.Text.Json z tymi samymi JsonSerializerOptions co API, w tym UtcInstantJsonConverter. Nie używamy mapowania JSON typów złożonych/owned EF Core (ToJson) dla grafu: słowniki LocalizedText, unie i zagnieżdżone kolekcje są tam źle wspierane, a w pilotażu nie wykonujemy zapytań do wnętrza grafu. Typy BuildingGraphDraft i BuildingPackageV1 pozostają rekordami C#, ale żyją w warstwie usług, nie jako część modelu EF.

W pilotażu pełny dokument jest zapisywany po kliknięciu „Zapisz”. Wysyłany jest expectedVersion. Zapis wykonuje atomowy update warunkowany DraftVersion; konflikt daje 409, nie nadpisuje cudzych zmian. Zakładamy jedną osobę edytującą, ale chronimy także przed dwiema otwartymi kartami. Niezapisane zmiany są sygnalizowane przy opuszczaniu ekranu. Nie wdrażamy współpracy w czasie rzeczywistym.

### Publiczny kontrakt BuildingPackageV1

- schemaVersion: 1; buildingId; revisionId; publishedAt (chwila UTC); name: LocalizedText; mainStartNodeId; publicMarkers: {id,nodeId}[].
- floors: { id, label: LocalizedText, order, assetId, widthMeters, heightMeters }[]. order jest kolejnością, nie etykietą widoczną dla pacjenta.
- nodes: { id, floorId, x, y, kind, label: LocalizedText, description: LocalizedText, isPublicStart }[]. kind: waypoint | entrance | elevator | stairs | landmark.
- edges: { id, fromNodeId, toNodeId, kind, connectorId: string | null, levelChange: 'up' | 'down' | null, bidirectional, isEnabled, lengthMeters, forwardInstructionOverride: LocalizedText | null, reverseInstructionOverride: LocalizedText | null }[]. kind: corridor | elevator | stairs | steps | ramp. connectorId jest wymagany dla windy/schodów, null dla korytarza, stopni (`steps`) i pochylni (`ramp`); grupuje ten sam fizyczny łącznik między kondygnacjami albo platformę między poziomami jednego piętra (rozdział 15). levelChange jest wymagany dla `steps` i `ramp` i opisuje zmianę poziomu przy przejściu from→to (przy przejściu odwrotnym kierunek się odwraca); dla pozostałych rodzajów jest null. Nie zawiera rzędnych. Override jest opcjonalną wskazówką dla konkretnego kierunku przejścia, nie obowiązkowym opisem każdej krawędzi.
- destinations: { id, nodeId, name: LocalizedText, aliases: Record<string,string[]>, unavailableReason: LocalizedText | null }[].
- routing: { walkingMetersPerSecond, elevatorBoardingSeconds, elevatorSecondsPerFloor, stairsSecondsPerFloor, stepsPenaltySeconds, policyVersion }. Koszt `steps` i `ramp` to czas przejścia długości krawędzi; `steps` dodaje stepsPenaltySeconds (propozycja początkowa: 10 s).
- assets: { id, url, contentType, sha256 }[]; wyłącznie uproszczone podkłady przeznaczone do publikacji.

Identyfikatory: UUID v7. W .NET używamy typu Guid i jawnego generowania Guid.CreateVersion7(); nie istnieje osobny typ kolumny „GuidV7”. PostgreSQL przechowuje klucze encji i odpowiadające im FK w natywnych kolumnach uuid, nie varchar/text. API serializuje je jako standardowy tekst UUID, a TypeScript używa string. Wewnątrz JSONB identyfikatory pozostają tekstem UUID, ponieważ są elementami dokumentu JSON, nie osobnymi kolumnami relacyjnymi. Wszystkie nowe identyfikatory biznesowe, w tym punkty, przejścia, kondygnacje, łączniki i QR, mają wersję 7; edytor generuje nowe ID elementów przez zgodny generator UUID v7 w TypeScript. API sprawdza poprawność i unikalność, ale identyfikator nigdy nie zastępuje autoryzacji. Używamy IdentityUser<Guid>, IdentityRole<Guid> i zgodnego kontekstu Identity, z jawnym nadaniem v7 podczas tworzenia konta/roli. CreatedBy/UpdatedBy/DeletedBy/PublishedBy mają typ Guid lub Guid? w .NET i uuid w PostgreSQL, z null tylko w opisanych przypadkach operacji systemowych. Techniczne tabele bibliotek zachowują własne wymagane rodzaje kluczy. Czasu utworzenia nie odtwarzamy z UUID zamiast CreatedAt.

LocalizedText = Record<string,string>, wymagane niepuste pl dla nazw publicznych. Brak en/ru oznacza fallback do pl. Payload nie zawiera OrganizationMember, tożsamości autorów, sekretów, ścieżek plików ani planów technicznych. Granice pilotażu: do 5 000 węzłów, 15 000 połączeń i 10 MiB JSON na budynek; przekroczenie jest jawnym błędem walidacji, a nie przycięciem danych.

Backend publikuje OpenAPI; openapi-typescript generuje typy używane przez oba pakiety TS. Klient przy pobieraniu sprawdza obsługiwaną wersję i podstawową poprawność pakietu, a silnik odrzuca nieprawidłowe dane wejściowe. Test kontraktu deserializuje tę samą przykładową publikację w .NET i TypeScript.

Wspólny zestaw zgodności walidatorów (decyzja z 29 października 2026 r.): reguły strukturalne i topologiczne są zaimplementowane dwa razy (GraphValidator w .NET, validatePackage w TypeScript), więc obie implementacje uruchamiają te same przypadki z katalogu testdata/conformance/. Katalog valid/ zawiera pakiety, które muszą przejść; invalid/ — po jednym pliku na regułę, każdy z towarzyszącym plikiem oczekiwań (kod błędu i ścieżka pola). xUnit i Vitest wczytują katalog dynamicznie, więc nowy przypadek automatycznie trafia do obu zestawów. Każda nowa reguła walidacji wymaga dodania przypadku invalid/. Kody błędów są wspólne dla obu implementacji. Plik oczekiwań ma postać `{scope: 'package' | 'graph', errors: [{code, path}]}`, a path jest JSON Pointerem (RFC 6901) do miejsca błędu w pakiecie, np. `/edges/3/connectorId`; obie implementacje zwracają identyczne ścieżki. Przypadki `package` (pola tylko pakietu: schemaVersion, publicMarkers, assets, metadane rewizji) sprawdza wyłącznie walidator TypeScript; przypadki `graph` sprawdzają oba walidatory — .NET od chwili powstania GraphValidator (plan, zadanie 5).

BuildingGraphDraft ma pola name, mainStartNodeId, floors, nodes, edges, destinations i routing, zgodne z publicznym pakietem, ale bez metadanych rewizji, publicMarkers i publicznych URL assetów. BuildingDraftDto = {version, graph, markers}; QrMarkerDraft = {id,nodeId,isActive}. Backend nadaje metadane i buduje publiczne URL podczas publikacji. BuildingGraphDraft odwołuje się do MapAsset przez assetId. Nie przyjmujemy dowolnych URL assetów z draftu.

Draft może zawierać dane nieukończone (doprecyzowanie z 30 listopada 2026 r.): w BuildingGraphDraft nullable są mainStartNodeId, floor.assetId, floor.widthMeters i floor.heightMeters (do kalibracji), a LocalizedText może mieć pustą wartość pl. Zapis draftu (walidacja Save) odrzuca kodem 400 wyłącznie naruszenia integralności: duplikaty i niepoprawny format id, odwołania do nieistniejących elementów, liczby nieskończone lub ujemne odległości, naruszenia topologii łączników i reguł `steps`/`ramp`. Kompletność (niepuste nazwy pl, mainStartNodeId, skalibrowane piętra z assetem, osiągalność celów) sprawdza dopiero walidacja Publish i blokuje tylko publikację. BuildingPackageV1 jest zawsze kompletny.

## 4. Współrzędne i podkłady

Układ lokalny na kondygnację: metry, początek w lewym górnym rogu podkładu, x w prawo, y w dół. Każde piętro ma niezależny układ; nie łączymy pięter na podstawie podobnych współrzędnych. Połączenia pionowe są jawne.

Adapter Leaflet mapuje (x,y) na [-y,x], a bounds obrazu to [[-heightMeters,0],[0,widthMeters]]. Cała konwersja pozostaje w jednym pliku. Współrzędne nie są utożsamiane z rozdzielczością obrazu. Po zmianie wymiarów/zakresu podkładu nie przesuwamy istniejących punktów automatycznie.

Kalibracja edytora: dwa kliknięcia na podkładzie i podanie znanej odległości w metrach. Z tego wyznaczamy skalę i proporcjonalne wymiary. Wymaga planu bez rozciągnięcia i obrócenia względem przyjętej orientacji. Zmiana skali istniejącego piętra wymaga jawnego przeliczenia punktów albo ponownego przygotowania; pilotaż blokuje taką zmianę, jeśli istnieją węzły. Przesuwanie czy zoom nie zmieniają skali danych.

Źródłowy PDF/CAD jest materiałem do uproszczenia poza Navilo. Rysunek może powstać jako SVG, ale pierwsza wersja uploadu przyjmuje PNG i WebP: dłuższy bok maks. 4096 px i plik maks. 5 MiB, z walidacją rzeczywistego formatu i wymiarów (decyzja z 29 października 2026 r.; wcześniej 20 MiB / 25 MP). Zalecany rozmiar to ok. 1 MB WebP na piętro. Ogranicza to pamięć zdekodowanego obrazu na telefonie (4096×4096 RGBA ≈ 64 MB zamiast ≈ 100 MB dla 25 MP) i czas pobrania przez sieć komórkową; przy typowym piętrze 100–150 m daje to ok. 3–4 cm na piksel, co wystarcza do nanoszenia punktów. Aplikacja nie skaluje obrazów sama — podkład przygotowuje się w tych granicach poza Navilo. Podkład nie zawiera tłumaczonych nazw oddziałów; nazwy są warstwą aplikacji. To wybór autora ograniczający zakres bezpiecznej obsługi dowolnego SVG, nie założenie o formacie planów szpitala. Jakość przy powiększeniu sprawdzić na telefonie przed przygotowaniem siedmiu podkładów.

## 5. Trasy i instrukcje

Interfejs silnika: findRoute(pkg, {startNodeId, destinationId, mode}) -> RouteResult. mode: optimal | noElevators | noStairs. Wynik ma status ok | alreadyAtDestination | noRoute | invalidInput, nodeIds, edge traversals z kierunkiem, totalCostSeconds i floorSegments. Nie zwracamy czasu jako obietnicy rzeczywistego dotarcia.

Algorytm: Dijkstra z nieujemnymi wagami. Najpierw wykluczamy isEnabled=false i krawędzie zakazane przez tryb. bidirectional=false dopuszcza tylko from→to. Przejścia korytarzowe, stopnie (`steps`) i pochylnie (`ramp`) muszą być na tym samym piętrze, schody (`stairs`) łączą różne piętra, a winda łączy różne piętra albo — jako platforma — dwa poziomy tego samego piętra (rozdział 15). Połączenie windy tworzymy tylko dla kondygnacji rzeczywiście przez nią obsługiwanych; istnienie punktu „winda” nie wystarcza. Połączenia nie zawierają obszarów prywatnych; ich isEnabled nie jest sposobem ukrywania poufnych danych w publicznym pakiecie.

Topologia łączników jest walidowana: każdy węzeł windy należy do dokładnie jednego connectorId windy, a wszystkie incydentne krawędzie elevator mają ten sam identyfikator i końce typu elevator. Dwie windy na piętrze muszą mieć dwa osobne węzły, połączone ewentualnie korytarzem. Analogicznie grupujemy schody; krawędź stairs nie może używać connectorId windy. Łącznik międzykondygnacyjny ma najwyżej jeden węzeł na kondygnację; platforma jednego piętra (rozdział 15) ma dokładnie dwa węzły na tym samym piętrze. Zakazane są połączenia do samego siebie. Dzięki temu stanów (nodeId,elevatorConnectorId|null) jest najwyżej 2×liczba węzłów; limit rozmiaru grafu nie ukrywa dowolnego mnożnika liczby wind. Backend i walidator TS odrzucają naruszenie tych reguł, sprawdzane wspólnymi przypadkami z testdata/conformance/, a test wydajności uwzględnia wiele różnych wind.

Początkowa polityka wag (propozycja do kalibracji): marsz 1 m/s, wejście do windy 15 s, przejazd 8 s na różnicę order, schody 60 s na różnicę order. Parametry są danymi publikacji i mogą być poprawione po spacerze testowym. Ciąg kolejnych krawędzi tej samej windy w obliczeniach kosztuje wejście tylko raz: stan wyszukiwania obejmuje nodeId i bieżący elevator connectorId lub null. Przejście korytarzem, schodami, stopniami (`steps`) albo pochylnią (`ramp`) resetuje bieżący elevator connectorId. Rekomendacja wagi ma promować windę na typowych trasach szpitala, bez bezwarunkowej gwarancji wyboru windy kosztem dowolnie długiego obejścia.

Instrukcje: buildRouteSteps(pkg, route, locale) -> RouteStep[]. RouteStep zawiera obok gotowego tekstu pola strukturalne (manewr, piętro, odległość, zmiana poziomu, punkt orientacyjny), aby UI mogło dobrać ikonę i opis dla czytnika ekranu; szablony tekstów są katalogami komunikatów w pakiecie navigation, niezależnymi od i18next (szczegóły: plan, zadanie 4). Domyślnie generujemy je automatycznie z kolejności punktów, geometrii, długości i typów przejść. Nie wymagamy ręcznego opisu każdej krawędzi. Teksty powstają z tłumaczonych szablonów z parametrami, np. „Idź prosto około {meters} m”, „Skręć w prawo”, „Wjedź windą na {floor}”, „Cel znajduje się przy {landmark}”. Nie używamy AI do generowania wskazówek w czasie korzystania przez pacjenta.

Kolejne odcinki tego samego piętra i zgodnego kierunku łączymy w jeden krok i sumujemy ich długości. Skręt wyznaczamy z kierunku wejścia i wyjścia na węźle, uwzględniając oś y skierowaną w dół. Początkowe progi do kalibracji: do 30° kontynuacja, powyżej 30° do 150° skręt zgodny ze znakiem kąta, powyżej 150° zawrócenie. Testy geometrii obejmują obie strony, odwrotną trasę i granice progów; progi są parametrami generatora, nie cechami pojedynczej mapy. Zmiana piętra resetuje ciąg korytarzowy. Kolejne krawędzie tego samego łącznika pionowego są scalane w jeden komunikat z docelową kondygnacją.

ForwardInstructionOverride i reverseInstructionOverride są opcjonalnymi wskazówkami autorki przy nietypowych przejściach. W danym kierunku zastępują automatyczny opis odcinka, ale nie zmieniają trasy ani ograniczeń. Generator zachowuje informację o manewrze przed odcinkiem, jeżeli wskazówka jest tylko opisem przejścia; edytor pokazuje wynik całego kroku, aby sprawdzić brak sprzeczności. Nie łączy odcinków przez granicę override. Brak wskazówki dla kierunku odwrotnego oznacza generację geometryczną, nie automatyczne odwracanie ręcznego tekstu. Dodana wskazówka musi mieć treść pl; brak en/ru korzysta z fallbacku.

Pierwszy odcinek po QR/ręcznym wyborze oraz po wyjściu z windy/schodów nie ma znanej orientacji pacjenta. Generator nie używa wtedy względnego „w lewo/w prawo” bez odniesienia. Może odwołać się do nazwanego punktu orientacyjnego, którego widoczność autorka potwierdza w podglądzie i budynku. Gdy sam graf nie wystarcza do czytelnego rozpoczęcia, autorka dodaje wskazówkę w tym konkretnym kierunku, np. „Kieruj się w stronę rejestracji”. Edytor ostrzega o startach/wyjściach bez opisanego odniesienia; geometria nie potrafi potwierdzić widoczności tablic i drzwi. Tę część sprawdzamy w spacerze testowym, zamiast zakładać pełną automatyzację orientacji.

Publikacja nie wymaga ręcznych instrukcji na wszystkich krawędziach. Wymaga poprawnej geometrii, nazw miejsc i poprawności tych override, które faktycznie dodano. Autorka ocenia automatyczne instrukcje w podglądzie i akceptuje je po sprawdzeniu w budynku. W UI pokazujemy kroki i odcinek mapy na danym piętrze; „Dalej” to ręczne przeglądanie, nie potwierdzenie śledzenia pozycji. Nazwa początku to „Punkt startowy”, bez ruchomego znacznika pozycji.

Wariant noStairs wyklucza schody i stopnie (`steps`), a noElevators windy i platformy we wszystkich przypadkach; pochylnie (`ramp`) są dozwolone w każdym wariancie. Awaria/wyłączenie windy w danych daje alternatywę zgodną z wariantem lub noRoute. Silnik nie wraca do zakazanego środka transportu. Równe koszty rozstrzygamy deterministycznie według identyfikatorów, aby podgląd i pacjent widzieli ten sam wynik.

## 6. API i publikacja

Wszystkie operacje administracyjne wymagają członkostwa w organizacji budynku. Nie przyjmujemy OrganizationId z formularza jako dowodu uprawnienia. Nieuprawniony odczyt konkretnego budynku daje 404, niezalogowany 401. API nie przekierowuje żądań JSON do HTML logowania.

| Endpoint | Kontrakt |
|---|---|
| GET /api/auth/csrf | Zwraca token do nagłówka X-CSRF-TOKEN i ustanawia powiązane ciasteczko |
| POST /api/auth/mfa/setup | Po haśle, dla konta bez MFA: klucz i URI otpauth do kodu QR; po potwierdzeniu pierwszym kodem zwraca jednorazowo 10 kodów odzyskiwania |
| POST /api/auth/mfa/verify | code albo recoveryCode; kończy logowanie dwuskładnikowe; limit prób i lockout |
| POST /api/auth/login | email, password; poza środowiskiem Development odpowiedź wskazuje wymagany krok MFA (weryfikacja albo konfiguracja) i nie daje dostępu do API administracyjnego; sesja cookie; generyczny błąd logowania, ograniczenie liczby prób |
| POST /api/auth/logout | Wymaga CSRF; kończy sesję |
| GET /api/auth/me | Użytkownik i dostępne organizacje; 401 bez sesji |
| GET /api/admin/buildings | Lista tylko dostępnych budynków |
| POST /api/admin/buildings | organizationId, name; autoryzacja członkostwa; zwraca id i draftVersion |
| GET /api/admin/buildings/{id}/draft | BuildingDraftDto: version, graph, markers |
| PUT /api/admin/buildings/{id}/draft | expectedVersion, graph, markers; atomowy zapis; zwraca nową version |
| POST /api/admin/buildings/{id}/assets | multipart z podkładem; zapis metadanych i treści w PostgreSQL w jednej transakcji; zwraca MapAssetDto; plik nie jest od razu publiczny |
| GET /api/admin/buildings/{id}/assets/{assetId} | Chroniony podgląd pliku |
| POST /api/admin/buildings/{id}/validate | expectedVersion; strukturalne błędy i ostrzeżenia; nie publikuje |
| POST /api/admin/buildings/{id}/publish | expectedVersion; autorka potwierdza akceptację tras; pełna walidacja po stronie serwera i transakcja |
| GET /api/admin/buildings/{id}/markers/{markerId}/qr | SVG kodu QR i nazwa punktu; osobny widok HTML do wydruku |
| GET /api/public/buildings | Tylko budynki mające publikację, bez danych roboczych |
| GET /api/public/buildings/{id}/current | Pełny BuildingPackageV1 wskazany przez CurrentRevisionId: graf, cele, publicMarkers, revisionId, publishedAt i URL niezmiennych assetów; spójny odczyt, ETag i rewalidacja |
| GET /api/public/buildings/{id}/assets/{assetId} | Niezmienny plik wskazany w co najmniej jednej zachowanej publikacji aktywnego budynku; nie dowolny plik z dysku ani podkład tylko roboczy |

Walidacja struktury: skończone liczby, dozwolone zakresy współrzędnych, unikalne id, poprawne odwołania, dodatnia skala, nieujemne wagi, kompletne polskie nazwy, poprawność opcjonalnych override i assetów. Brak override nie jest błędem. Odrzucamy NaN/Infinity, ujemne odległości i dangling references. Taki sam błąd ma kod maszynowy, lokalizację pola i komunikat do przetłumaczenia.

Przed publikacją backend sprawdza też osiągalność każdego aktywnego celu z głównego startu dla optimal. Jawnie oznaczony cel „brak trasy” musi być potwierdzonym wyjątkiem w danych (unavailableReason: LocalizedText | null w Destination), a nie pominięty po cichu; dla trybów wykluczających wystarczy ostrzeżenie o noRoute. Główny start wskazuje mainStartNodeId. Checker osiągalności w .NET jest BFS po dozwolonych kierunkach, nie drugim silnikiem wyboru optymalnej trasy.

Publikacja: w transakcji blokujemy wybrany Building, sprawdzamy expectedVersion, tworzymy snapshot publicznego DTO i numer rewizji, aktualizujemy CurrentRevisionId oraz zwiększamy DraftVersion. Rewizja, wskaźnik i nowa wersja robocza zmieniają się razem. Odpowiedź publikacji zawiera revisionId, number i draftVersion do odświeżenia edytora. Dwie publikacje tego samego expectedVersion dają jeden sukces i jeden 409; ponowienie po utracie odpowiedzi wymaga odczytu aktualnego stanu, a nie automatycznej drugiej publikacji. Nie kopiujemy zmiennych URL podkładów; assety są niezmienne. Stare rewizje i assety zostają na czas pilotażu. Nie ma automatycznego usuwania plików.

Publiczne API nie wymaga od klienta wyboru revisionId i nie udostępnia na pilotaż osobnego manifestu ani endpointu pakietów historycznych. Backend odczytuje current jako jedną spójną publikację; jeżeli w trakcie odczytu powstanie nowa, odpowiedź nadal zawiera jeden kompletny snapshot. revisionId pozostaje w odpowiedzi jako identyfikacja danych i podstawa ETag.

current: Cache-Control no-cache z ETag wynikającym z revisionId. Przed nowym wyznaczeniem klient pobiera current zwykłym fetch z domyślnym trybem cache; rewalidację przez If-None-Match i obsługę 304 wykonuje cache HTTP przeglądarki, a aplikacja zawsze otrzymuje kompletną odpowiedź 200 z pełnym pakietem (decyzja z 29 października 2026 r.). Klient nie przechowuje własnej pary etag/pakiet i nie wysyła If-None-Match ręcznie. Zmianę publikacji rozpoznaje po revisionId w pakiecie: inny revisionId oznacza zastąpienie pakietu w całości i ponowną walidację startu/celu. Assety mają niezmienną zawartość pod assetId i długi cache z immutable; nowy podkład zawsze dostaje nowe Id, a pakiet zawiera gotowe URL. Nie używamy zmiennego URL typu current/map.png. Przy błędzie odświeżenia informujemy o braku możliwości sprawdzenia aktualności. Otwarta trasa nie jest aktualizowana na żywo; pokazujemy datę publikacji i przycisk ponownego wyznaczenia. Publiczny odczyt assetów zawsze sprawdza aktywny budynek oraz odniesienie w zachowanej publikacji, także gdy jest to asset starszego pakietu otwartego wcześniej przez pacjenta.

## 7. QR i trwałość identyfikatorów

Kod drukowany: https://<domena-navilo>/b/{buildingId}/q/{markerId}. Autorka posiada własną domenę (ustalenie z 30 listopada 2026 r.); stały adres aplikacji w tej domenie (rejestrator OVH, rekord DNS wskazujący Railway) ustalamy przed drukiem stałych oznaczeń. Domena techniczna Railway służy wyłącznie do testów. buildingId wskazuje, którego current pobrać, a markerId jest rozwiązywany wewnątrz tego pakietu. Nie wpisujemy numeru rewizji, nodeId ani nazwy oddziału do QR. Zmiana nazwy nie zmienia markerId ani nodeId.

Publiczna trasa QR otwiera aplikację i pobiera current budynku podanego w URL. Dopiero z publicMarkers tego samego pakietu odczytuje nodeId dla markerId. Nie ma osobnego endpointu rozwiązującego marker ani automatycznego logowania. Cel w sessionStorage jest tylko wskazówką: zachowujemy go po kolejnym QR wyłącznie w tym samym budynku i jeśli nadal istnieje. Nowy budynek usuwa poprzedni cel. Nie używamy wybranego celu jako dowodu pozycji.

Stan wyboru zachowuje source: {kind:'qr',markerId} lub {kind:'manual'}. Po pobraniu nowego current ponownie odczytujemy markerId w publicMarkers. Zmienione przypisanie zastępuje poprzedni start nawet wtedy, gdy stary nodeId nadal istnieje; brak markera usuwa start i wymaga nowego wyboru. Marker podany dla innego buildingId nie jest rozpoznawany. Graf, mapping QR i odwołania do podkładów zawsze pochodzą z tej samej odpowiedzi pakietu. To migawka aktualna w momencie odczytu, nie obietnica braku publikacji po odpowiedzi.

Zapis draftu blokuje usunięcie węzła z aktywnym markerem; trzeba najpierw jawnie dezaktywować marker. Po publikacji dezaktywacji stary QR daje komunikat „Ten punkt nie jest już dostępny” i wybór początku. Zmiana mapowania markera działa dopiero po publikacji; dane robocze markerów nie mogą wpływać na pacjenta. Snapshot zawiera publicMarkers: {id,nodeId}[] (bez sekretów). Reaktywacja zachowuje identyfikator.

## 8. Pliki i Railway

Propozycja na pilotaż: jedna usługa aplikacji + PostgreSQL, oba w jednym regionie UE, z prywatnym połączeniem do bazy. React jest budowany w etapie Node wieloetapowego Dockerfile i kopiowany do wwwroot; runtime zawiera .NET, nie serwer developerski Vite. Aplikacja nasłuchuje na PORT i 0.0.0.0, ma /health/live oraz /health/ready. Migrations bundle jest uruchamiany kontrolowanie przed publikacją wersji aplikacji; nie wykonujemy równoległych migracji przy każdym żądaniu/startującej replice.

Mapy zapisujemy przez IMapAssetStore w PostgreSQL (tabela MapAssetContent, kolumna bytea), nie na dysku kontenera ani w wwwroot (decyzja z 29 października 2026 r.). Przy kilkunastu podkładach rozmiar bazy pozostaje mały, a jedna kopia zapasowa i jedno odtworzenie obejmują dane i mapy razem. Backend nie ufa nazwie pliku użytkownika i nigdy nie wykonuje pliku jako kodu. Przed zapisem sprawdza format, liczbę pikseli i rozmiar. Metadane i treść zapisuje w jednej transakcji, więc nie powstają osierocone pliki. Endpointy sprawdzają przynależność assetu do budynku i rewizji. Publiczny odczyt wysyła nagłówek immutable, więc baza obsługuje głównie pierwsze pobranie danego podkładu. Surowych planów szpitala nie wgrywamy do tego magazynu.

Jedna replika aplikacji w pilotażu. Brak wolumenu pozwala Railway wdrażać nową wersję bez przestoju związanego z odłączaniem dysku. IMapAssetStore pozwala później przejść na magazyn obiektowy bez zmiany grafu i kontraktu; wymagałoby to jednorazowej migracji treści z bazy.

Na początek aplikacja pacjenta i PostgreSQL bez usypiania; to propozycja autora do sprawdzenia w pomiarach, nie wcześniejsze ustalenie. Mierzymy przez tydzień zużycie CPU, RAM, storage i transfer oraz projekcję miesięczną. Zestawienie obejmuje też istniejący projekt Hobby, podatki, domenę, pocztę i backupy. Limit 100 zł to cel budżetowy, nie gwarancja kosztu. Alert kosztowy jest preferowany przed blokującym limitem, który może wyłączyć wszystkie usługi workspace. Zmiany limitu wymagają świadomej decyzji autorki.

Codzienne backupy bazy (obejmują mapy) oraz niezależny eksport pg_dump poza projektem Railway. Minimum 7 dni historii, z kontrolą kosztu. Przed pilotażem przywracamy bazę do osobnego środowiska i otwieramy QR do opublikowanego budynku, sprawdzając wyświetlenie podkładów. Kopia tylko w tym samym projekcie Railway nie spełnia celu. Zmiany deploymentu i migracji mają instrukcję powrotu, migracje niszczące dane nie są automatycznym rollbackiem.

## 9. Identity i izolacja danych

Konta operator tworzy poleceniem administracyjnym jednorazowo, z nadaniem członkostwa. Nie wystawiamy endpointu register przez MapIdentityApi bez ograniczeń. Wyłączona publiczna rejestracja jest testowana przez bezpośrednie żądanie HTTP, nie tylko brak przycisku w React.

Cookie: prefiks `__Host-`, HttpOnly, Secure w produkcji, SameSite=Strict (zmiana z Lax 30 listopada 2026 r.; panel i API działają pod tym samym origin), 8 h sesji bez automatycznego przedłużania w pilotażu. Logowanie chronią dodatkowo osobny limit prób i logowanie dwuskładnikowe TOTP (rozdział 14). Ochrona CSRF obejmuje login, logout i wszystkie zapisy panelu. Token CSRF nie jest tokenem logowania; frontend pobiera go z dedykowanego endpointu i odświeża po zalogowaniu lub wylogowaniu, ponieważ tożsamość sesji się zmienia. Przy utracie sesji zachowujemy niezapisany stan w pamięci karty i prosimy o ponowne logowanie, nie zapisujemy sekretów w localStorage. Dane robocze nie trafiają do analityki ani logów żądań.

Klucze Data Protection przechowujemy trwale przez EF Core w PostgreSQL; ich backup obejmuje baza. Nie polegamy na efemerycznym dysku kontenera. Parametry połączenia i hasła znajdują się w sekretach Railway. W pilotażu nie ma resetu hasła przez e-mail ani dostawcy poczty: zmianę hasła i blokadę konta wykonuje operator poleceniem CLI (zmiana hasła odświeża security stamp, co unieważnia istniejące sesje). Reset przez e-mail z tokenami Identity i IEmailSender dodamy przed udostępnieniem kont kolejnym osobom. W pilotażu bez Google, MFA można dodać po wdrożeniu podstawowego procesu; sam operator musi używać silnego unikalnego hasła.

Autoryzacja sprawdza OrganizationMember dla każdego odczytu i zapisu administracyjnego, również assetów, QR, walidacji i publikacji. Testy zawierają dwie organizacje mimo jednego klienta w pilotażu. Anonimowe API udostępnia tylko publikacje. Logowanie nie jest wywoływane przy wejściu pacjenta.

## 10. Minimalny edytor i model pracy

Widok na komputerze: lista pięter, mapa, formularz wybranego elementu, jawne tryby „Przesuwanie mapy”, „Dodaj punkt”, „Połącz punkty”. Tryb łączenia nie tworzy punktu przy omyłkowym kliknięciu tła. Podgląd trasy wybiera start, cel i jeden z trzech wariantów. Zmiany i podgląd są lokalne do jawnego zapisu/publikacji.

Usuwanie punktu z przejściami wymaga potwierdzenia zależnych połączeń; aktywny QR blokuje usunięcie. Po zmianie podkładu na ten sam zakres zachowujemy punkty; inny zakres wymaga ponownego przygotowania piętra. Pierwsza wersja nie ma undo/redo, wielozaznaczania, snapowania ani edycji ścian. Wspólny rysunek może być użyty na kilku piętrach.

Duplikowanie piętra (decyzja z 29 października 2026 r., w zakresie pilotażu): polecenie „Duplikuj piętro” tworzy nową kondygnację z tym samym assetId, wymiarami i kalibracją, podaną etykietą i order. Kopiuje punkty z ich typem, położeniem, nazwą i opisem oraz przejścia korytarzowe, nadając nowe UUID v7. Nie kopiuje celów, punktów QR, isPublicStart, mainStartNodeId ani ręcznych wskazówek (override), bo odnoszą się do konkretnego miejsca. Skopiowane punkty windy i schodów mogą zostać od razu połączone z odpowiednikiem na piętrze źródłowym krawędzią tego samego connectorId (opcja domyślnie włączona); autorka usuwa połączenie tam, gdzie winda nie zatrzymuje się na danym piętrze. Kopiowanie łańcuchowo (1→2, 2→3…) buduje w ten sposób ciąg łączników. Podkład skopiowanego piętra można potem wymienić na inny o tym samym zakresie bez przesuwania punktów. Polecenie działa lokalnie w edytorze, a wynik podlega zwykłemu zapisowi, walidacji i publikacji.

## 11. Punkty kontrolne i kryteria pomiarowe

Daty punktów kontrolnych z wersji z 29 października 2026 r. są nieaktualne; obowiązuje kolejność. Numery zadań odnoszą się do planu implementacji.

1. Zatwierdzony projekt interfejsu (zadanie 1) oraz działające repozytorium, GitHub Project, CI i skany bezpieczeństwa (zadanie 2).
2. Przykładowy plan, jedna uproszczona mapa, znana odległość do kalibracji, etykiety pięter, główny start, wybrane wejścia docelowe; działający pierwszy przepływ na danych testowych (zadania 3–4).
3. Edytor zapisuje piętra z punktami i połączeniami; po zadaniu 7 autorka wprowadza jedno rzeczywiste piętro z połączeniami i mierzy czas przygotowania danych (zadania 5–7).
4. **Decyzja „kontynuujemy / zmieniamy założenia”** (decyzja z 29 października 2026 r.) bezpośrednio po punkcie 3. Na podstawie zmierzonego czasu: (a) uproszczenia jednego podkładu, (b) naniesienia grafu jednego piętra w edytorze i (c) pozostałego zakresu programistycznego autorka szacuje łączny czas do przygotowania danych wszystkich pięter. Jeśli szacunek mieści się w budżecie godzin — kontynuujemy według planu. Jeśli nie — ustalamy jedną z opcji: dodatkowe godziny lub pomoc przy przygotowaniu podkładów, przesunięcie terminu albo uzgodnioną zmianę zakresu. Nie zdejmujemy pięter automatycznie. Wynik i uzasadnienie zapisujemy w prywatnych notatkach autorki poza repozytorium (zanonimizowane podsumowanie w docs/pilot/README.md).
5. Publikacja, QR i działająca trasa między piętrami; wdrożenie z własną domeną, tygodniowy pomiar Railway i korekta parametrów (zadania 8–9, 11).
6. Dane wszystkich kondygnacji pilotażu przygotowane i sprawdzone; od tej chwili brak nowych funkcji bez zmiany terminu lub zasobów (zadania 10, 12).
7. Testy z pięcioma osobami nieznającymi tras, minimum dwa zadania na osobę, w miarę możliwości z udziałem osoby z obniżoną ostrością wzroku. Proponowany próg: co najmniej 8/10 zadań ukończonych bez pytania o drogę i zero tras przez niedozwolone przejścia. Mała próba służy wykryciu problemów, nie dowodowi skuteczności dla całej populacji.
8. Poprawki, próba odtworzenia, wydruk i montaż QR, sprawdzenie na miejscu.
9. Uruchomienie pilotażu w terminie ustalonym przez autorkę.

Propozycje technicznych progów: trasa testowa do 5 000 węzłów / 15 000 krawędzi liczona poniżej 500 ms na fizycznym telefonie testowym; aplikacja z jedną mapą do interakcji w ciągu 5 s w co najmniej 9 z 10 prób na sieci szpitalnej, przy jawnie zapisanym urządzeniu i warunkach. To cele do sprawdzenia, nie obietnice bez pomiaru. Jeśli nieosiągalne, zapisujemy przyczynę i zmieniamy zasoby/format map przed uruchomieniem.

Brak planów, czasochłonne upraszczanie rysunków lub niemożność przetestowania danych przed etapem testów z użytkownikami wymagają ponownej rozmowy o zasobach i terminie. Nie zdejmujemy siedmiu kondygnacji z zakresu i nie zastępujemy spacerów testami automatycznymi.

## 12. Akceptacja i dalsze doprecyzowanie

Projekt zaakceptowano 29 października 2026 r., w tym .NET 10 (zmienione na .NET 11 30 listopada 2026 r.), wspólny host React i API, dokument roboczy grafu w JSONB, PNG/WebP na wejściu do edytora, automatyczne instrukcje z opcjonalnymi wskazówkami, metry i kalibrację, wolumen map (zastąpiony przechowywaniem w PostgreSQL, rozdział 13) oraz początkowy pomiar wdrożenia bez usypiania. Akceptacja obejmuje opisane zasady audytu, UUID v7, UTC, soft delete (odłożony na czas po pilotażu, rozdział 13) i uproszczone current. Następnie doprecyzowano, że soft delete dotyczy istotnych rekordów biznesowych, bez pojedynczych elementów grafu. Progi testów z punktu 11 stanowią cele do sprawdzenia w opisanych warunkach, nie gwarancje bez pomiaru. Szczegóły bibliotek i kodu należy doprecyzować w planie zadań bez rozszerzania produktu. Akceptacja projektu nie oznacza utworzenia usług Railway ani rozpoczęcia implementacji.

## 13. Zmiany po przeglądzie architektury (29 października 2026 r.)

Po przeglądzie architektury użytkowniczka zatwierdziła trzy zmiany zakresu (1–3) i pięć doprecyzowań technicznych (4–8). Architektura, kontrakt BuildingPackageV1 i silnik tras pozostają bez zmian.

1. **Odchudzony zakres kont i audytu na pilotaż.** Pozostają: ASP.NET Core Identity z logowaniem, sesja w ciasteczku, CSRF, OrganizationId na budynku ze sprawdzaniem członkostwa (test z dwiema organizacjami), audyt Created*/Updated* przez interceptor, UUID v7, DraftVersion i kontrakt chwil UTC. Odłożone: soft delete z przywracaniem, unieważnianie sesji usuniętych kont, reset hasła przez e-mail i transport SMTP (w zamian polecenie CLI operatora), rozróżnienie ról Owner/Editor, macierz testów stref czasowych backendu i testy precyzji mikrosekund. Wszystkie odłożone elementy można dodać później migracją bez zmiany publicznego kontraktu.
2. **Duplikowanie piętra w edytorze** w zakresie pilotażu (rozdział 10), aby przy niemal identycznych kondygnacjach nanosić tylko różnice.
3. **Podkłady w PostgreSQL** (bytea w tabeli MapAssetContent) zamiast wolumenu /data/maps (rozdział 8). Jedna kopia zapasowa i jedno odtworzenie; wdrożenia bez wolumenu.
4. **Mniejszy limit podkładu:** dłuższy bok maks. 4096 px, plik maks. 5 MiB, zalecane ok. 1 MB WebP (rozdział 4).
5. **Wspólny zestaw zgodności walidatorów** w testdata/conformance/, uruchamiany przez xUnit i Vitest (rozdział 3).
6. **Rewalidacja current przez cache HTTP przeglądarki** zamiast ręcznej obsługi ETag w kliencie; serwer nadal zwraca ETag i 304 (rozdział 6).
7. **Graf w jsonb jako string** z jawną serializacją System.Text.Json, bez mapowania JSON typów złożonych EF Core (rozdział 3).
8. **Punkt decyzyjny** (pierwotnie 12 listopada; od 30 listopada 2026 r. bez daty, po zadaniu 7 planu) oparty na zmierzonym czasie przygotowania podkładu i piętra (rozdział 11).

## 14. Bezpieczeństwo i proces zmian (30 listopada 2026 r.)

Wymaganie użytkowniczki: aplikacja ma być maksymalnie zabezpieczona przed botami i włamaniami, a każdy PR do `main` poprzedza audyt bezpieczeństwa.

**Model zagrożeń pilotażu.** Część publiczna jest anonimowa i tylko do odczytu: główne ryzyka to scraping, atak kosztowy (transfer i CPU na Railway) oraz DDoS. Panel administracyjny ma zapis i publikację: ryzyka to przejęcie konta (zgadywanie haseł, credential stuffing), CSRF, XSS przez dane grafu, nadużycie uploadu, wyciek danych roboczych lub innej organizacji. Infrastruktura: wyciek sekretów, podatne zależności, błędna konfiguracja.

**Warstwa brzegowa — Railway (decyzja autorki z 30 listopada 2026 r.).** W pilotażu nie stawiamy Cloudflare przed aplikacją. Ochronę DDoS zapewnia domyślnie brzeg Railway (Fastly); w razie zalewu botów lub nagłego wzrostu kosztów autorka włącza „Under Attack Mode” zgodnie z procedurą docs/operations/incident-bots.md. Ta sama procedura opisuje awaryjne wstawienie Cloudflare (plan darmowy) przed Railway: przeniesienie DNS z OVH, sekretny nagłówek pochodzenia, adres klienta z `CF-Connecting-IP`, reguły WAF i limity — wdrażane tylko po decyzji autorki. Domena pozostaje w OVH z włączonym DNSSEC, blokadą transferu i MFA na koncie. Nie używamy Turnstile ani innej CAPTCHY.

**Warstwa aplikacji.** ASP.NET Core RateLimiter: globalny limit per IP dla API publicznego, ostry limit per IP i per konto dla logowania, 429 z Retry-After. Identity lockout, minimum 14 znaków hasła, logowanie dwuskładnikowe TOTP (aplikacja uwierzytelniająca, 10 jednorazowych kodów odzyskiwania) wymagane dla wszystkich kont administratorów poza środowiskiem Development — tam wyłączone konfiguracją, a próba wyłączenia w innym środowisku blokuje start aplikacji; reset MFA wyłącznie poleceniem operatora, sesja w ciasteczku `__Host-` HttpOnly, Secure, SameSite=Strict, CSRF dla wszystkich zapisów. Nagłówki: Content-Security-Policy bez `unsafe-inline`/`unsafe-eval` dla skryptów i z `frame-ancestors 'none'`, HSTS, X-Content-Type-Options `nosniff`, Referrer-Policy, Permissions-Policy; brak nagłówków ujawniających serwer. Limity rozmiaru żądań; upload z walidacją rzeczywistego formatu. Dane z grafu wyświetlane wyłącznie jako tekst. Zasoby frontendu (w tym krój pisma) serwowane z własnego origin, bez zewnętrznych CDN. Kontener uruchamiany jako użytkownik bez uprawnień root; baza dostępna tylko przez prywatną sieć Railway, z użytkownikiem aplikacji bez uprawnień administracyjnych.

**Polityka CSP.** Jedna polityka dla całej aplikacji: `default-src 'self'`, `script-src 'self'`, `style-src 'self'`, `img-src 'self' data:`, `frame-ancestors 'none'`, bez wyjątków dla zewnętrznych domen. Leaflet ustawia style przez API DOM, co nie wymaga `unsafe-inline`; jeśli test e2e wykaże naruszenie CSP, decyzję o wyjątku podejmuje autorka.

**Adres IP klienta.** Rate limiter i lockout opierają się na adresie klienta wyznaczanym w jednym komponencie (ClientIpResolver). Domyślnie jest to adres połączenia; w produkcji — nagłówek ustawiany przez brzeg Railway, ustalony i zweryfikowany na wdrożeniu (plan, zadanie 11) testem, że podrobiony przez klienta X-Forwarded-For lub X-Real-IP nie zmienia wyznaczonego adresu.

**Repozytorium i CI.** GitHub Actions od zadania 2: gitleaks (historia i każdy PR), skan podatności zależności .NET i npm z blokadą przy znaleziskach wysokich, analiza statyczna CodeQL, secret scanning z push protection, Trivy dla obrazu, OWASP ZAP baseline dla wdrożenia testowego, Dependabot, akcje przypięte do SHA, minimalne uprawnienia `GITHUB_TOKEN`. Plany źródłowe szpitala są wykluczone przez .gitignore i dodatkowo sprawdzane w CI.

**Audyt bezpieczeństwa przed każdym PR do `main`.** Część automatyczna (CI jak wyżej) oraz przegląd zmian pod kątem bezpieczeństwa: `/security-review` w Claude Code na diffie PR i checklista z szablonu PR (uwierzytelnienie i autoryzacja, izolacja organizacji, walidacja wejścia, ujawnianie danych, sekrety, nagłówki i CSP, limity, zależności). Wynik i decyzja dla każdego znaleziska trafiają do sekcji „Security audit” opisu PR. Znaleziska wysokie i krytyczne blokują merge; świadome przyjęcie ryzyka wymaga decyzji autorki zapisanej w PR. Merge wykonuje autorka.

**Repozytorium publiczne** (decyzja autorki z 30 listopada 2026 r.). Daje bezpłatnie CodeQL, secret scanning z push protection i egzekwowane rulesets dla `main` (wymagany PR, zielone CI, zakaz force push). Konsekwencje: kod, dokumentacja i cała historia są publiczne, więc nie mogą zawierać sekretów, planów źródłowych, danych osobowych ani szczegółów z planów technicznych wykraczających poza zgodę szpitala na uproszczone mapy. Commity używają adresu e-mail no-reply GitHub. Przed pierwszym push przeglądamy historię i dokumentację (plan, zadanie 2).

**Anonimowość szpitala.** Repozytorium nie może zawierać niczego, co pozwala jednoznacznie zidentyfikować szpital: nazwy szpitala i miejscowości, oznaczeń budynków i bloków, rzędnych i wymiarów z planów ani konkretnych nazw oddziałów i poradni (tylko nazwy ogólne). Dotyczy kodu, dokumentacji, danych testowych i fixture, opisów PR, issue i commitów. Rzeczywiste dane szpitala istnieją tylko w bazie produkcyjnej i w prywatnych notatkach autorki. Audyt bezpieczeństwa PR obejmuje sprawdzenie tej zasady.

**Śledzenie prac.** GitHub Projects: każde zadanie planu jest issue w projekcie „Navilo pilot” (Todo, In progress, In review, Done); PR zamyka issue.

## 15. Zmiany poziomu w obrębie kondygnacji

Otrzymane plany parteru pokazują, że części budynku mają różne poziomy odniesienia. Na jednej nazwanej kondygnacji występuje więc różnica wysokości rzędu metra, pokonywana schodami, pochylnią lub dźwigiem między częściami budynku. Pierwotny model (rozdział 5) dopuszczał schody i windy wyłącznie między różnymi kondygnacjami.

**Decyzja autorki z 30 listopada 2026 r.: przyjęto.** Dwa nowe rodzaje krawędzi w obrębie jednego piętra: `steps` (kilka stopni; wykluczane w wariancie noStairs, dozwolone w pozostałych) i `ramp` (pochylnia; dozwolona we wszystkich wariantach), bez connectorId. Platforma lub dźwig między poziomami tego samego piętra jest modelowany jako `elevator` z własnym connectorId i dokładnie dwoma węzłami na tym piętrze; łącznik jest więc albo międzykondygnacyjny (najwyżej jeden węzeł na kondygnację), albo platformą jednego piętra (dokładnie dwa węzły), co zachowuje ograniczenie liczby stanów wyszukiwania. Odrzucona alternatywa: osobne „kondygnacje” dla każdego poziomu bloku — pacjent widzi na oznakowaniu jeden parter. Zmiana wchodzi do BuildingPackageV1 przed pierwszą publikacją. Węzły po obu stronach `steps`/`ramp` są zwykłymi punktami (waypoint lub landmark).

## 16. Dostępność dla osób niedowidzących (30 listopada 2026 r.)

Wymaganie użytkowniczki: szczególna uwaga na dostępność dla osób niedowidzących. Minimum dla całej aplikacji: WCAG 2.2 AA. Dla ścieżki pacjenta dodatkowo: kontrast tekstu instrukcji ≥ 7:1, pozostałego tekstu ≥ 4.5:1, elementów graficznych ≥ 3:1; poprawne działanie przy powiększeniu tekstu do 200% i systemowym dużym rozmiarze czcionki (jednostki rem, brak poziomego przewijania przy 320 px); cele dotyku ≥ 48×48 px; widoczny fokus; pełna obsługa VoiceOver i TalkBack z ogłaszaniem zmiany kroku; obsługa `prefers-reduced-motion`, `prefers-color-scheme` i wymuszonego wysokiego kontrastu; brak limitów czasu; trasa w pełni zrozumiała bez mapy, a mapa rozróżnialna bez koloru. Szczegóły ustala projekt UI (zadanie 1). Weryfikacja: axe-core w testach Playwright w CI, testy ręczne z czytnikami ekranu na fizycznych telefonach, udział osoby z obniżoną ostrością wzroku w testach z użytkownikami, jeśli to możliwe.

Typowy użytkownik (ustalenie użytkowniczki): rodzic z dzieckiem, zestresowany, raczej z dzieckiem w nosidełku niż z wózkiem — telefon w jednej ręce i podzielona uwaga. Projekt UI uwzględnia obsługę jedną ręką i minimum decyzji na ekranie.

## 17. Konwencje kodu i bazy (30 listopada 2026 r.)

- Cały kod, identyfikatory, nazwy testów, komunikaty commitów (Conventional Commits), tytuły i opisy PR oraz komunikaty logów są po angielsku. Komentarze tylko tam, gdzie są niezbędne do zrozumienia nieoczywistej decyzji, po angielsku. Dokumentacja projektu pozostaje po polsku; teksty interfejsu wyłącznie w plikach tłumaczeń.
- Nazwy w PostgreSQL w snake_case: tabele (np. `building_revision`, `map_asset_content`, `organization_member`), kolumny (`created_at`, `draft_version`), klucze, indeksy i ograniczenia, także dla tabel Identity i Data Protection. Klasy i właściwości C# zachowują konwencje .NET (PascalCase), a JSON API camelCase. Konwencję zapewnia pakiet EFCore.NamingConventions. Jeżeli nie ma wersji zgodnej z EF Core 11 albo nie działa poprawnie (także dla tabel Identity i Data Protection), realizacja zatrzymuje się i autorka decyduje o dalszym postępowaniu; nie wprowadzamy własnej konwencji bez jej decyzji (ustalenie z 30 listopada 2026 r.). Test sprawdza nazwy w modelu i migracji.
- Nazwy encji w rozdziale 3 (np. MapAssetContent, BuildingRevision) oznaczają typy C#; odpowiadające im tabele mają nazwy snake_case.

## 18. Zmiany z 30 listopada 2026 r.

Na podstawie uwag użytkowniczki: projekt interfejsu jako pierwsze zadanie planu, przed implementacją; repozytorium GitHub, GitHub Projects, CI i audyt bezpieczeństwa przed każdym PR od drugiego zadania; maksymalna ochrona przed botami i włamaniami (rozdział 14); dostępność dla osób niedowidzących (rozdział 16); .NET 11, EF Core 11 i Npgsql 11; snake_case w bazie i kod po angielsku (rozdział 17); daty i harmonogram nieaktualne (rozdział 11 opisuje kolejność). Na podstawie analizy otrzymanych planów: różnice poziomów w obrębie parteru — przyjęto krawędzie `steps` i `ramp` oraz platformę jednego piętra (rozdział 15). Decyzje autorki: repozytorium publiczne (rozdział 14), wykorzystanie posiadanej domeny (rozdział 7), EFCore.NamingConventions z eskalacją do autorki w razie problemów (rozdział 17). Sesja administratora: SameSite=Strict i prefiks `__Host-` zamiast SameSite=Lax. Po niezależnym przeglądzie gotowości: format przypadków conformance (zakres, JSON Pointer), reguły walidacji draftu (Save/Publish) i pola nullable, pole levelChange dla `steps`/`ramp`, strukturalny RouteStep i katalogi szablonów instrukcji, jedna CSP bez wyjątków, wyznaczanie adresu IP klienta, rezygnacja z Cloudflare i Turnstile na rzecz ochrony Railway i logowania dwuskładnikowego TOTP (wyłączonego w środowisku Development) — decyzja autorki, punkt decyzyjny po zadaniu 7, mapa zależności zadań w planie. Wszystkie zmiany z 30 listopada 2026 r. zostały zaakceptowane przez autorkę tego samego dnia.

## Źródła techniczne sprawdzone 29 października 2026 r.

- [Wdrożenie ASP.NET Core na Railway](https://docs.railway.com/guides/aspnet-core): Dockerfile i port runtime.
- [Stabilne wydanie Leaflet](https://leafletjs.com/download.html) i [lokalny układ współrzędnych](https://leafletjs.com/examples/crs-simple/crs-simple.html).
- [Npgsql — JSON](https://www.npgsql.org/efcore/mapping/json.html).
- [ASP.NET Core Data Protection](https://learn.microsoft.com/en-us/aspnet/core/security/data-protection/configuration/overview?view=aspnetcore-10.0).
- [Railway — backupy](https://docs.railway.com/guides/postgres-backups-restores), [usypianie](https://docs.railway.com/deployments/serverless) i [koszty](https://docs.railway.com/pricing/plans).

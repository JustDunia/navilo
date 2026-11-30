# Navilo — PRD v1.0

Data: 29 października 2026 r.
Status: zaakceptowany przez użytkowniczkę 29 października 2026 r. Dokument określa wymagania produktu; nie jest projektem technicznym ani planem implementacji. Kwestie jawnie pozostawione do decyzji zachowują ten status.

## 1. Problem i cel

Pacjenci i odwiedzający mają trudności z odnalezieniem oddziałów w dużym szpitalu. Navilo ma pomóc osobie nieznającej budynku dotrzeć od wejścia do szpitala do właściwego wejścia na oddział, do poradni, bądź innych lokalizacji, dzięki jasnym instrukcjom dojścia i pomocniczej mapie.

Podstawowy scenariusz: użytkownik skanuje kod QR w budynku, otwiera aplikację w przeglądarce, wybiera oddział i otrzymuje trasę. Może też otworzyć aplikację przez link i samodzielnie wskazać punkt startowy.

## 2. Ustalenia użytkowniczki

- Pierwszym odbiorcą jest szpital pilotażowy, z którego personelem autorka ma stały kontakt.
- Pilotaż obejmie oddziały w jednym głównym skrzydle: 7 kondygnacji, po 1–3 oddziały na kondygnację. Daje to orientacyjnie 7–21 celów; dokładna lista nie jest jeszcze ustalona.
- Wszystkie siedem kondygnacji ma być dostępne w dniu startu. Według użytkowniczki układ pięter jest niemal identyczny, co powinno ograniczyć dodatkową pracę przy przygotowaniu danych.
- Autorka otrzyma od szpitala pełne, aktualne plany techniczne. Format plików nie jest jeszcze znany; zostanie rozpoznany po ich otrzymaniu.
- Zgoda na publiczne udostępnienie uproszczonych map obejmuje cały szpital. Nie rozszerza to zakresu pierwszego pilotażu: na start nadal obowiązuje główne skrzydło z siedmioma kondygnacjami.
- Pierwszy budynek może przygotować użytkowniczka.
- Do pełnego ukończenia panelu administratora autorka utrzymuje mapy i dane nawigacyjne, w tym wprowadza oraz publikuje aktualizacje. Podział odpowiedzialności po ukończeniu panelu pozostaje do ustalenia.
- Autorka otrzymuje informacje o zmianach w szpitalu na bieżąco i może wprowadzać aktualizacje w ciągu kilku dni od otrzymania informacji. Pilotaż nie zakłada natychmiastowego odzwierciedlania zmian w budynku.
- W pilotażu wystarczy aplikacja webowa. Wymaganie pełnego działania offline zostaje odłożone; roboczo zakładamy dostęp do internetu podczas korzystania.
- Pacjent nie zakłada konta i nie loguje się.
- Warianty tras: optymalny (domyślny), bez windy oraz bez schodów. W tym szpitalu typowym sposobem zmiany kondygnacji jest korzystanie z windy; wariant domyślny powinien to uwzględniać.
- W pilotażu zakres dostępności tras ograniczamy do wykluczenia schodów i korzystania z windy przy zmianie kondygnacji. Pozostałe kryteria dostępności tras odkładamy na później; nie blokują pierwszego uruchomienia.
- Domyślnym językiem jest polski. Pilotaż może być wyłącznie po polsku; od początku wymagane jest przygotowanie projektu do wielojęzyczności, aby dodanie kolejnego języka wymagało jedynie dostarczenia tłumaczeń i ich włączenia, bez przebudowy aplikacji.
- Pierwszym dodatkowym językiem po pilotażu będzie angielski. Poprawność tłumaczeń zweryfikuje autorka.
- Po języku angielskim planowane jest dodanie języka rosyjskiego i ukraińskiego.
- Aplikacja ma być publicznie dostępna, a dostęp nowych administratorów ograniczony na początku rozwoju.
- Hosting publicznej aplikacji pozostaje w gestii autorki. Wybrany dostawca: Railway. Szczegóły wdrożenia i konfiguracji zasobów zostaną określone w projekcie technicznym.
- Budżet na utrzymanie podczas pilotażu: 100 zł miesięcznie. Dobór hostingu powinien uwzględniać aplikację, bazę danych, przechowywanie map i kopie zapasowe oraz pozostawiać rezerwę na pozostałe koszty. Założenie robocze: limit dotyczy całkowitego wydatku, z uwzględnieniem podatków.
- Autorka korzysta już z Railway dla innej aplikacji i pozytywnie ocenia platformę. Railway został wybrany do hostingu Navilo. Przy ocenie budżetu należy rozróżnić koszty obecnej aplikacji, zasady rozliczenia workspace i koszty samego Navilo.
- Obecna aplikacja autorki działa na Railway Hobby, z usypianiem przy bezczynności; jest używana przez około 20 osób przez kilka dni w miesiącu i mieści się w uwzględnionych w planie 5 USD zużycia. Ten profil użycia nie jest oszacowaniem kosztów Navilo. Dla Navilo koszt i czas pierwszego otwarcia trzeba zmierzyć na rzeczywistym wdrożeniu, uwzględniając bazę, mapy i kopie zapasowe.
- Szpital wyraża zgodę na umieszczenie kodów QR.
- Autorka zna budynek i samodzielnie weryfikuje oraz akceptuje trasy przed publikacją; nie jest wymagany dodatkowy etap zatwierdzania przez inną osobę ze szpitala.
- Docelowo rozważane są aplikacja mobilna działająca offline, kioski i subskrypcje.
- Ciągłe pozycjonowanie, beacony i śledzenie ruchu użytkowników są poza pierwszym etapem, ale projekt od początku ma uwzględniać możliwość ich późniejszego dołączenia.
- AR jest na razie wykluczone z planowanego zakresu; projekt nie musi uwzględniać przygotowania do tej funkcji.
- Główne doświadczenie autorki to backend .NET. Zna również technologie webowe i mobilne .NET oraz miała styczność z React i Vue.
- Wybrany frontend: React + TypeScript. Autorka najłatwiej rozumie kod Blazor, ale wybiera React ze względu na bezpośrednią integrację z bibliotekami JavaScript i przyszłym edytorem map. Konkretne biblioteki i narzędzia wymagają osobnego doboru.
- Wyznaczanie tras odbywa się w przeglądarce, w TypeScript. Silnik jest niezależny od Reacta i biblioteki map. Backend udostępnia opublikowane dane budynku; pełne działanie offline nadal pozostaje poza pilotażem.
- Publiczne pobieranie danych: jeden endpoint current zwraca spójny pakiet aktualnej publikacji, w tym graf, przypisania QR i URL niezmiennych podkładów. Frontend nie musi wskazywać revisionId w żądaniu. Wersjonowanie pozostaje w backendzie i identyfikatorze odpowiedzi; rewalidacja używa ETag. QR zawiera buildingId oraz markerId, aby nie wymagać osobnego resolvera.
- Wybrana biblioteka prezentacji map: Leaflet, z lokalnym układem współrzędnych dla rzutów kondygnacji. Podkłady, tłumaczone etykiety i trasa pozostają osobnymi warstwami.
- Wybrana baza danych: PostgreSQL. Dostęp do danych: Entity Framework Core z dostawcą Npgsql.
- Identyfikatory encji: UUID v7. W .NET typ Guid, w relacyjnych kolumnach PostgreSQL typ uuid, w kontrakcie JSON i TypeScript string. Dotyczy też kluczy użytkowników i odwołań audytowych; dane osadzone w JSONB zachowują tekstową reprezentację UUID.
- Audyt CreatedAt/CreatedBy/UpdatedAt/UpdatedBy obejmuje odpowiednie edytowalne rekordy biznesowe. Soft delete istotnych rekordów (organizacji, członkostwa, kont, budynków, podkładów i markerów QR) jest odłożony na czas po pilotażu (decyzja z 29 października 2026 r. po przeglądzie architektury); w pilotażu panel nie usuwa tych rekordów, a markery QR wyłącza się przez IsActive. Elementy grafu usuwamy z wersji roboczej bez flag usunięcia i archiwum per element; opublikowane snapshoty pozostają niezmienne.
- Momenty zdarzeń zapisujemy w UTC i przekazujemy w jednoznacznym formacie API. Daty w interfejsie są prezentowane w strefie urządzenia i formacie wybranego języka. Nie dodajemy teraz konfiguracji strefy budynku ani godzin otwarcia i harmonogramów.
- Lokalna deweloperka: backend .NET uruchamiany z IDE, React przez Vite, PostgreSQL w Dockerze. Od początku podstawowe logi strukturalne, identyfikator żądania/TraceId i centralna obsługa błędów. Aspire i dodatkowy stos obserwowalności odkładamy do konkretnej potrzeby. Produkcyjny Dockerfile i próbne wdrożenie Railway przygotowujemy wcześnie, bez obowiązku codziennej pracy aplikacji w kontenerach.
- Pilotaż obejmuje minimalny edytor wizualny do przygotowania i aktualizacji danych nawigacyjnych przez autorkę. Ręczne wpisywanie współrzędnych i połączeń w plikach nie jest podstawowym sposobem pracy.
- Wybrane uwierzytelnianie administratorów: ASP.NET Core Identity w backendzie Navilo. Na start logowanie e-mailem i hasłem oraz sesja w ciasteczku HttpOnly i Secure, z ochroną operacji zapisu przed CSRF. Konta tworzy autorka, bez publicznej rejestracji. W przyszłości możliwe dodanie logowania przez Google powiązanego z kontem Navilo. Keycloak nie jest elementem przyjętego rozwiązania.
- Budżet pracy autorki: około 6 godzin tygodniowo, ze wsparciem agentów AI.
- Termin uruchomienia pilotażu: **do ustalenia**. Pierwotny termin 11 grudnia 2026 r. i wszystkie daty etapów w dokumentach są nieaktualne (ustalenie z 30 listopada 2026 r.); obowiązuje kolejność prac z planu implementacji.
- Ustalenia z 30 listopada 2026 r.:
  - Typowy użytkownik: rodzic z dzieckiem, zestresowany, raczej z dzieckiem w nosidełku niż z wózkiem.
  - Interfejs użytkownika jest projektowany przed rozpoczęciem implementacji; projekt UI jest pierwszym etapem planu.
  - Aplikacja ma być maksymalnie zabezpieczona przed botami i włamaniami. Każdy PR do głównej gałęzi poprzedza audyt bezpieczeństwa.
  - Pipeline CI powstaje na początku prac. Planowanie i śledzenie projektu odbywa się w GitHub Projects.
  - Szczególna uwaga na dostępność aplikacji dla osób niedowidzących.
  - Backend w .NET 11 i EF Core 11.
  - Nazwy tabel i atrybutów w bazie w snake_case.
  - Cały kod po angielsku; komentarzy w kodzie jak najmniej, a niezbędne po angielsku.
  - Otrzymane plany techniczne obejmują na razie jedno piętro (parter) kilku bloków; to wektorowe pliki PDF.
  - Repozytorium GitHub projektu jest publiczne. Nic w repozytorium nie może pozwolić jednoznacznie zidentyfikować szpitala: bez nazwy szpitala, a nazwy oddziałów tylko ogólne.
  - Autorka posiada już własną domenę (rejestrator OVH); zostanie użyta dla aplikacji i kodów QR.
  - W pilotażu bez Cloudflare i bez CAPTCHY: ochrona DDoS hostingu, limity w aplikacji, a Cloudflare jako procedura awaryjna.
  - Administratorzy logują się z uwierzytelnianiem dwuskładnikowym (aplikacja z kodami); w trybie deweloperskim jest ono wyłączone.
  - Zmiany poziomu w obrębie jednego piętra (stopnie, pochylnie, platformy między blokami) są częścią modelu tras; stopnie są wykluczane w wariancie bez schodów.
- Dotychczasowe PDF-y to materiał historyczny. Ich wybory technologiczne, harmonogramy, koszty i założenie open source nie są zatwierdzonymi wymaganiami.

## 3. Proponowany zakres pilotażu — do potwierdzenia

Poniższe decyzje są propozycjami autora PRD, a nie ustaleniami użytkowniczki.

### Aplikacja pacjenta

- Jedna aplikacja webowa dostosowana do telefonu; bez obowiązku instalacji.
- QR zawiera publiczny adres HTTPS wskazujący budynek i trwały identyfikator punktu startowego. Zwykły aparat telefonu wystarcza do pierwszego otwarcia; własny skaner w aplikacji nie jest wymagany w pilotażu.
- Otwarcie ze zwykłego linku pozwala wybrać start z listy nazwanych punktów.
- Wyszukiwarka celów obsługuje nazwę oddziału i skonfigurowane alternatywne nazwy. Nie przewidujemy wyszukiwania danych pacjentów.
- Trasa zawiera instrukcje tekstowe i widok mapy z odcinkami na odpowiednich kondygnacjach. Zmiana piętra jest wyraźnie opisana.
- Nie ma ciągłego śledzenia pozycji ani automatycznego rozpoznawania ukończonych kroków. Punkt na mapie oznacza znany punkt startowy, a nie bieżącą pozycję.
- Ponowne otwarcie QR zawsze pozwala rozpocząć trasę od nowego miejsca. Zachowanie wcześniej wybranego celu to funkcja do sprawdzenia technicznego i testu na telefonach; nie obiecujemy go bezwarunkowo między różnymi przeglądarkami.
- Ręczny wybór nowego startu umożliwia ponowne wyznaczenie trasy bez skanowania.
- Zgodnie z ustalonym wymaganiem: język domyślny to polski, a projekt od początku jest przygotowany do wielojęzyczności. Pilotaż nie wymaga udostępnienia dodatkowego języka.
- Czytelny tekst, duże elementy dotykowe, obsługa czytników ekranu w podstawowym przepływie i przekazywanie informacji także innymi środkami niż kolor.
- Zgodnie z ustaleniem z 30 listopada 2026 r. dostępność dla osób niedowidzących jest wymaganiem priorytetowym: wysoki kontrast, działanie przy powiększonym tekście, pełna obsługa czytników ekranu i trasa zrozumiała bez mapy. Szczegółowe kryteria określa projekt techniczny (rozdział 16) i projekt UI.
- Obsługa jedną ręką i minimum decyzji na ekranie, ponieważ typowy użytkownik trzyma dziecko i działa w stresie.

### Przygotowanie do wielojęzyczności — wymaganie ustalone, szczegóły proponowane

- Teksty interfejsu, komunikaty błędów i szablony instrukcji dojścia są oddzielone od kodu i przygotowane do tłumaczenia. Dodanie języka polega na dostarczeniu tłumaczeń i ich włączeniu w istniejącym mechanizmie; nie wymaga zmian komponentów, logiki tras ani struktury danych. Mechanizm uwzględnia odmianę komunikatów i formatowanie wartości zależnie od języka.
- Dane budynku umożliwiają przechowywanie tłumaczeń nazw i opisów oddziałów, punktów orientacyjnych oraz ręcznie przygotowanych instrukcji. Identyfikatory miejsc, połączenia i kody QR nie zależą od języka.
- Mechanizm wyboru języka jest przygotowany od początku. Przy jednym opublikowanym języku przełącznik nie musi być widoczny; po włączeniu kolejnych języków pozwala zmienić język bez utraty wybranego miejsca startowego i celu. Wersja polska jest domyślna; przy braku tłumaczenia konkretnej treści wyświetlana jest jej polska wersja.
- Nazwa zgodna z fizycznym oznakowaniem szpitala pozostaje dostępna również w obcojęzycznej wersji, aby pacjent mógł rozpoznać cel na tablicach. Wyszukiwanie uwzględnia nazwy w wybranym języku i oryginalne nazwy polskie.
- Przygotowanie danych, także w wariancie plikowym bez panelu, uwzględnia tłumaczenia od pierwszej wersji. Uproszczone mapy powinny pozwalać na wyświetlanie tłumaczonych etykiet bez ponownego przygotowywania całego obrazu.
- Angielski jest pierwszym dodatkowym językiem planowanym po pilotażu; autorka zweryfikuje poprawność tłumaczeń interfejsu, nazw i opisów miejsc oraz instrukcji dojścia przed ich publikacją. Kompletna wersja angielska nie jest warunkiem uruchomienia pilotażu po polsku; gotowość projektu do dodawania tłumaczeń jest obowiązkowa od pierwszej wersji.
- Następnie planowana jest wersja rosyjska i ukraińska, dodawana przez ten sam mechanizm tłumaczeń. Sposób weryfikacji rosyjskich i ukraińskich tłumaczeń zostanie określony przy ich przygotowaniu i nie blokuje pilotażu.

### Model tras

- Mapa obejmuje cały niezbędny ciąg dojścia od wejścia do szpitala do skrzydła, nawet jeśli fragment prowadzi poza skrzydłem.
- Cele oznaczają konkretne, potwierdzone wejścia dla pacjentów lub odwiedzających, a nie środek obszaru oddziału na planie.
- Rzuty są tłem. Trasy wynikają z osobno zdefiniowanych, dozwolonych przejść i połączeń między kondygnacjami.
- Trzy warianty zgodne z ustaleniem: **optymalny** (domyślny), **bez windy**, **bez schodów**.
- **Optymalny:** wybiera rekomendowaną trasę, uwzględniając długość i wygodę przejścia oraz preferowanie windy przy zmianie kondygnacji. Może korzystać z wind i schodów; nie oznacza automatycznego wyboru schodów tylko dlatego, że są bliżej. Dokładne wagi i reguły preferencji dobierzemy na rzeczywistych trasach. Pilotaż nie uwzględnia bieżącego czasu oczekiwania na windę, więc nie obiecuje najkrótszego rzeczywistego czasu dotarcia.
- **Bez windy:** wyklucza wszystkie połączenia windą; może prowadzić schodami.
- **Bez schodów:** wyklucza wszystkie schody; do zmiany kondygnacji wykorzystuje dozwolone windy. Jest to wystarczający zakres obsługi dostępności tras w pilotażu. Inne kryteria, np. szerokości drzwi, progi i szczegółowe przystosowanie dla wózków, pozostają poza pierwszym etapem. Wariant zachowuje nazwę „bez schodów”, odpowiadającą faktycznie uwzględnianemu kryterium.
- Wykluczenie windy lub schodów jest warunkiem, a nie miękką preferencją. Jeśli nie ma trasy spełniającej wybrany wariant, aplikacja informuje o tym i pozwala świadomie zmienić wariant; nie przełącza go samodzielnie.
- Przejścia zamknięte i niedostępne publicznie są wykluczone z wyznaczania tras.
- Brak dozwolonej drogi daje jasny komunikat; aplikacja nie zastępuje jej trasą przez niedostępne przejście.
- Instrukcje wykorzystują widoczne punkty orientacyjne i nazwy zgodne z oznakowaniem szpitala.
- Instrukcje są domyślnie generowane z geometrii i typów przejść, z możliwością dodania opcjonalnych wskazówek kierunkowych w trudnych miejscach. Nie wymagamy ręcznego opisu każdej krawędzi. Początek po QR i wyjście z windy wymagają odniesienia do otoczenia, ponieważ aplikacja nie zna kierunku patrzenia pacjenta.

### Panel roboczy i minimalny edytor

- Pierwszy budynek przygotowuje autorka. Minimalny wariant: konto administracyjne utworzone przez operatora, bez publicznej rejestracji; zaproszenia dla kolejnych osób w razie potrzeby.
- Logowanie panelu opiera się na ASP.NET Core Identity i sesji w ciasteczku. Późniejsze logowanie przez Google nie nadaje automatycznie dostępu do organizacji ani budynków; te uprawnienia są sprawdzane przez backend Navilo. Pacjenci nadal korzystają bez kont.
- Wgrywanie przygotowanych, uproszczonych podkładów kondygnacji, wybór piętra, powiększanie i przesuwanie widoku w Leaflet.
- Dodawanie punktów kliknięciem na mapie i korygowanie ich położenia przez przeciąganie. Edycja typu, nazwy i opisu punktu: m.in. punkt korytarza, wejście na oddział, winda, schody i punkt orientacyjny. Punkt QR może wskazywać wybrane miejsce startowe; nie każdy punkt grafu jest celem widocznym dla pacjenta.
- Łączenie wybranych punktów przejściami. Zakręty odwzorowujemy kolejnymi punktami, aby narysowana trasa odpowiadała przebiegowi korytarza. Połączenia między piętrami są wskazywane osobno, z typem winda lub schody i właściwymi punktami końcowymi.
- Duplikowanie piętra: skopiowanie punktów i przejść korytarzowych istniejącej kondygnacji na nową, z nowymi identyfikatorami, aby przy niemal identycznym układzie pięter nanosić tylko różnice. Cele, punkty QR i ręczne wskazówki nie są kopiowane; każde piętro nadal wymaga sprawdzenia (decyzja z 29 października 2026 r.).
- Poprawianie i usuwanie punktów oraz przejść. Usunięcie punktu z połączeniami wymaga potwierdzenia usunięcia zależnych połączeń lub wcześniejszego ich usunięcia; zapis nie może pozostawić odwołań do nieistniejących punktów. Punkt powiązany z opublikowanym QR nie jest usuwany bez rozstrzygnięcia skutków dla tego kodu.
- Oznaczanie wejść jako celów nawigacji, wskazywanie punktów startowych QR i wyłączanie przejść z użycia.
- Jawny zapis wersji roboczej i możliwość ponownego otwarcia zapisanych danych bez ręcznej edycji JSON. Dopracowany panel samoobsługowy dla kolejnych klientów pozostaje poza pilotażem.
- Edytor nanosi dane nawigacyjne na gotowy podkład. Nie obejmuje rysowania ścian i pomieszczeń ani automatycznego upraszczania technicznych planów CAD/PDF. Uproszczenie rysunku jest osobnym krokiem przygotowania danych.
- Założenie projektu: pierwsza wersja edytora jest przeznaczona do pracy na komputerze z myszą i klawiaturą; aplikacja pacjenta jest dostosowana do telefonu.
- Podgląd tras i ostrzeżenia o brakujących lub rozłączonych połączeniach przed publikacją.
- Podgląd używa tego samego silnika TypeScript co aplikacja pacjenta i umożliwia sprawdzenie wszystkich trzech wariantów tras na danych roboczych, bez ich publikowania.
- Rozdzielenie wersji roboczej od opublikowanej. Publiczny użytkownik otrzymuje spójny zestaw danych, nie mieszankę zmian.
- Generowanie drukowalnych QR z czytelną nazwą lokalizacji; zmiana nazwy miejsca nie wymusza ponownego wydruku kodu.
- Możliwość zamknięcia przejścia lub zmiany celu, sprawdzenia skutków i opublikowania aktualizacji.
- Publiczna aplikacja używa wyłącznie uproszczonych materiałów zatwierdzonych do udostępnienia przez szpital. Źródłowe plany techniczne nie są publicznymi zasobami aplikacji.
- Zgodnie z ustaleniem autorka utrzymuje mapy i dane nawigacyjne do pełnego ukończenia panelu administratora. Dotyczy to również aktualizacji po uruchomieniu pilotażu. Późniejszy podział odpowiedzialności pozostaje do ustalenia.
- Informacje o zmianach docierają do autorki na bieżąco; wprowadzenie i publikacja aktualizacji mogą nastąpić w ciągu kilku dni. Jest to przyjęty sposób utrzymania danych podczas pilotażu, bez obsługi zmian w czasie rzeczywistym.

## 4. Czego nie obejmuje pierwsza wersja

- Natywne aplikacje Android/iOS, kioski, pełny tryb offline.
- Implementacja ciągłego pozycjonowania, beaconów i śledzenia ruchu użytkowników. Projekt uwzględnia możliwość ich późniejszego dodania zgodnie z rozdziałem 9.
- AR oraz przygotowanie architektury specjalnie pod tę funkcję są na razie poza planowanym zakresem.
- Automatyczne rozpoznawanie planów CAD/PDF i automatyczne tworzenie sieci przejść.
- Publiczne zakładanie kont administratorów, płatności i obsługa subskrypcji.
- Integracje z systemami medycznymi i dane pacjentów.
- Nawigacja ewakuacyjna i zastosowanie jako system alarmowy.
- Rozbudowane raporty i analityka zachowań.

To proponowane ograniczenia pilotażu, nie rezygnacja z przyszłego rozwoju.

## 5. Przygotowanie danych i uruchomienie

1. Otrzymać plany i ustalić dokładną listę celów oraz nazwy kondygnacji.
2. Przygotować prosty, czytelny podkład dla jednego reprezentatywnego ciągu dojścia: wejście, przejście do skrzydła, winda lub schody, wejście na oddział na innej kondygnacji.
3. Sprawdzić ten ciąg w budynku: dostęp publiczny, orientacja, oznakowanie, zasięg internetu i instrukcje.
4. Przygotować pozostałe dane wszystkich siedmiu kondygnacji i sprawdzić trasy przed publikacją. Przy podobnym układzie można wykorzystać wspólny wzorzec danych, ale każde piętro wymaga potwierdzenia celów, przejść i obsługi przez windy.
5. Rozmieścić oznaczenia QR w miejscach rozpoczęcia i odzyskiwania orientacji, korzystając z potwierdzonej zgody szpitala. Konkretne lokalizacje dobrać podczas sprawdzania tras.
6. Przeprowadzić testy z osobami nieznającymi budynku, poprawić miejsca powodujące pomyłki i dopiero udostępnić pilotaż szerzej.

Formaty wejściowe, sposób uproszczenia rzutów i skala wymaganej obróbki są do rozpoznania na przykładowych plikach.

## 6. Kryteria odbioru — propozycja

- Skan QR na testowym Androidzie i iPhonie otwiera właściwą lokalizację bez logowania i instalacji.
- Wejście przez link pozwala ręcznie wybrać start i cel.
- Każdy opublikowany oddział jest osiągalny z wejścia głównego właściwym, zweryfikowanym ciągiem dojścia albo ma jawnie oznaczony brak dostępnej trasy.
- Instrukcje zmiany kondygnacji wskazują właściwe schody lub windę oraz kondygnację docelową.
- Domyślnie wybierany jest wariant optymalny. Użytkownik może zmienić go na bez windy lub bez schodów bez ponownego wybierania początku i celu. Otrzymana trasa respektuje wykluczenie, a brak odpowiedniej drogi daje jasny komunikat zamiast trasy naruszającej wybór.
- W pilotażu weryfikacja wariantu bez schodów obejmuje wykluczenie schodów i poprawne połączenia windą między obsługiwanymi kondygnacjami. Dodatkowe kryteria dostępności tras nie są wymaganiem odbioru.
- Wyłączenie przejścia i publikacja powodują, że nowo wyznaczane trasy nie używają go. Już otwarta trasa nie jest automatycznie aktualizowana w tej wersji; moment odświeżenia wymaga czytelnego zachowania.
- Brak internetu lub błąd pobierania daje zrozumiały komunikat; aplikacja nie deklaruje gotowości do działania offline.
- Przed pilotażem mierzymy koszt wdrożenia na Railway, obejmujący aplikację, PostgreSQL, mapy i kopie zapasowe, oraz czas pierwszego otwarcia po QR. Budżet wynosi 100 zł miesięcznie. Włączenie usypiania nie wynika automatycznie z wyboru Railway; decyzja wymaga sprawdzenia zachowania po bezczynności i wpływu na dostępność aplikacji pacjenta.
- W podstawowym przepływie nie trzeba korzystać wyłącznie z mapy ani rozróżniać samych kolorów.
- Nieuprawniona osoba nie może edytować danych ani odczytać źródłowych planów technicznych.
- Edycja danych roboczych nie zmienia tras dostępnych publicznie przed publikacją.
- Autorka może w minimalnym edytorze wczytać podkład, dodać i przesunąć punkty, połączyć je przejściami, wskazać cel oraz połączenie windą lub schodami między piętrami. Po zapisaniu i ponownym otwarciu dane zachowują położenie oraz połączenia. Można poprawić lub usunąć błędne dane bez ręcznego wpisywania współrzędnych w plikach; nie powstają odwołania do usuniętych punktów.
- Podgląd trasy na danych roboczych respektuje wariant optymalny, bez windy i bez schodów oraz nie zmienia publicznie dostępnej wersji przed publikacją.
- Mechanizm wielojęzyczności jest sprawdzony na polskim i testowym zestawie tekstów angielskich: zmiana języka zachowuje początek i cel trasy, a brak tłumaczenia powoduje wyświetlenie polskiej treści zamiast pustego tekstu lub klucza tłumaczenia. Test nie wymaga kompletnej angielskiej wersji treści szpitala na dzień pilotażu.

## 7. Jak ocenić pilotaż

Główny wynik: użytkownik nieznający budynku dociera do właściwego wejścia na oddział bez pytania personelu o drogę.

W pierwszych testach wystarczy obserwacja i krótka karta testu, bez systemu śledzenia pacjentów. Zapisywać: ukończenie zadania, pomyłki, prośby o pomoc, problemy ze skanowaniem lub siecią i niezrozumiałe instrukcje. Osobno mierzyć czas przygotowania i poprawiania danych.

Liczba uczestników i próg powodzenia nie zostały ustalone. Należy je uzgodnić przed testem; nie są obecnie obietnicą produktu.

## 8. Czas i sposób pracy

> **Nieaktualne daty (30 listopada 2026 r.):** terminarz się przesunął. Daty i podział na tygodnie w tym rozdziale mają charakter historyczny; obowiązuje kolejność prac z planu implementacji, a nowy termin uruchomienia ustali autorka. Pozostałe zasady rozdziału (budżet godzin, warunek uruchomienia, punkty kontrolne jako kolejność ograniczania ryzyk) nadal obowiązują.

6 godzin tygodniowo oznacza około 24–26 godzin pracy autorki miesięcznie. Limit obejmuje decyzje produktowe, ocenę pracy AI, przygotowanie map, testy i utrzymanie.

Agenci AI mogą pomagać przy implementacji, dokumentacji i automatycznej weryfikacji. Nie zastąpią potwierdzenia faktycznej dostępności przejść, czytelności oznakowania ani testów z użytkownikami na miejscu.

Pilotaż ma ruszyć **11 grudnia 2026 r.** Od daty dokumentu do uruchomienia pozostaje sześć tygodni i jeden dzień. Do planowania przyjmujemy sześć tygodni, czyli około 36 godzin pracy autorki, obejmujących także przygotowanie danych, przegląd pracy agentów i testy w budynku. Nie jest to oszacowanie całkowitej pracy implementacyjnej agentów. Nie przepisujemy harmonogramów historycznych analiz. Potrzebne są przykładowy plan, inwentaryzacja jednej trasy i ocena nakładu przygotowania danych.

### Zakres pierwszego wydania i minimalny edytor

Wszystkie siedem kondygnacji jest wymagane na pierwsze uruchomienie. Niemal identyczny układ pięter pozwala przygotować wspólny wzorzec i nanosić różnice zamiast opracowywania każdego piętra od zera; edytor obsługuje w tym celu duplikowanie piętra. Nie zastępuje to sprawdzenia dostępności przejść i właściwych wejść na oddziały na każdej kondygnacji.

Pierwszy przyrost roboczy obejmuje jedną reprezentatywną trasę między kondygnacjami, a pilotaż udostępniany pacjentom obejmuje wszystkie siedem kondygnacji i uzgodnioną listę oddziałów. Nie traktujemy pierwszego przyrostu jako zmniejszenia zakresu pilotażu. Po przygotowaniu pierwszej trasy oceniamy rzeczywisty nakład pracy przy pozostałych danych.

Na pierwsze wydanie wybrano minimalny edytor wizualny opisany w rozdziale 3. Umożliwia przygotowanie grafu i jego poprawki na uproszczonym podkładzie, bez ręcznego wpisywania współrzędnych w plikach. Odkładamy rozbudowaną samoobsługę klientów i narzędzia rysowania lub automatycznej konwersji planów. Dane robocze pozostają oddzielone od opublikowanych, a źródłowe plany techniczne nie są udostępniane publicznie. Przygotowanie podkładów, budowa edytora i weryfikacja tras muszą być uwzględnione w budżecie czasu; wybór edytora nie jest potwierdzeniem oszacowania ich pracochłonności.

Proponowany podział sześciu tygodni przygotowań przed uruchomieniem 11 grudnia 2026 r. (budżet autorki, nie gwarancja realizacji):

- Tydzień 1, do 6 h: potwierdzenie zasad szpitala, odbiór planów, ustalenie listy celów na siedmiu kondygnacjach, sprawdzenie jednej trasy i zasięgu internetu oraz ocena możliwości wykorzystania wspólnego wzorca pięter.
- Tydzień 2, do 6 h: ocena działającego przepływu QR → wybór celu → instrukcje i mapa na jednej trasie; przegląd i weryfikacja rezultatów implementacji agentów.
- Tydzień 3, do 6 h: ocena minimalnego edytora na pierwszym podkładzie, zapis i korekta grafu, podgląd wariantów tras oraz dopracowanie instrukcji i publikacji danych. Prace implementacyjne agentów nad edytorem powinny rozpocząć się wcześniej, po ustaleniu kontraktu danych.
- Tydzień 4, do 6 h: przygotowanie pozostałych danych siedmiu kondygnacji, przejście publikowanych tras i korekty instrukcji.
- Tydzień 5, do 6 h: testy z osobami nieznającymi budynku, poprawki tras i kontrola publikowanych materiałów.
- Tydzień 6, do 6 h: rezerwa na poprawki, sprawdzenie gotowości wdrożenia, wydruk i montaż QR oraz ograniczone udostępnienie.

Warunek uruchomienia: każda udostępniona trasa jest sprawdzona w budynku, a uzgodnione cele na wszystkich siedmiu kondygnacjach są objęte pilotażem. W razie zagrożenia terminu ponownie uzgadniamy zasoby, termin lub zakres; nie zmniejszamy zakresu automatycznie i nie pomijamy weryfikacji. Założenie o sześciu godzinach tygodniowo i terminie sześciotygodniowym wymaga ponownej oceny, jeżeli plany lub akceptacja szpitala nie będą dostępne w pierwszym tygodniu.

Proponowane punkty kontrolne:

1. Uzgodniony zakres produktu i wymagania szpitala.
2. Sprawdzony scenariusz jednej trasy w rzeczywistym budynku.
3. Minimalny przepływ QR → cel → instrukcje i mapa na próbnych danych.
4. Minimalny edytor umożliwiający przygotowanie i korektę danych, następnie przygotowanie oraz weryfikacja danych wszystkich siedmiu kondygnacji i publikacja.
5. Testy z użytkownikami i ograniczone uruchomienie.

To kolejność ograniczania ryzyk, a nie gotowy plan programistyczny.

## 9. Technologia i przyszły rozwój

- Backend: .NET 11 z EF Core 11 (ustalenie z 30 listopada 2026 r.), zgodnie z kompetencjami autorki.
- Frontend: React + TypeScript; prezentacja map: Leaflet z lokalnym układem współrzędnych (CRS.Simple); baza danych: PostgreSQL z Entity Framework Core i Npgsql; hosting: Railway. Wybory pochodzą z rozmowy po akceptacji PRD. Szczegóły wdrożeń, przechowywania map i konfiguracji zasobów pozostają do projektu technicznego. Nie dziedziczymy automatycznie PostGIS, Redis, MAUI ani Aspire ze starych analiz.
- Tożsamość administratorów: ASP.NET Core Identity, bez osobnej usługi Keycloak. React korzysta z uwierzytelnionej sesji w ciasteczku; publiczna rejestracja pozostaje wyłączona. Architektura umożliwia późniejsze powiązanie konta z Google. Członkostwo w organizacjach i dostęp do budynków pozostają odpowiedzialnością Navilo, niezależnie od dostawcy logowania.
- Silnik tras: niezależny moduł TypeScript działający w przeglądarce, przyjmujący opublikowany graf, początek, cel i wariant trasy. Nie zależy od komponentów React, biblioteki map ani bezpośrednich wywołań API. Backend odpowiada za przechowywanie, weryfikację i publikację danych, a nie obliczanie każdej trasy pacjenta. Pobranie grafu nie oznacza jeszcze kompletnego trybu offline: zapis danych i zasobów oraz obsługa aktualizacji pozostają do późniejszego wdrożenia.
- Jeden wdrażany backend jest roboczą propozycją zamiast podziału na wiele niezależnych usług.
- Model danych powinien rozróżniać organizację, budynek i kondygnację. Przed przyjęciem drugiego klienta konieczna jest zweryfikowana izolacja danych i uprawnień.
- Należy rozdzielić dane budynku od sposobu ich prezentacji, aby w przyszłości mogły zasilać kiosk lub aplikację mobilną. Nie oznacza to budowania tych klientów teraz.
- Ustalanie pozycji należy oddzielić od wyznaczania trasy i jej prezentacji. W pilotażu pozycję początkową dostarcza QR lub ręczny wybór, a później można dołączyć inne źródła, w tym pozycjonowanie wykorzystujące beacony, bez przebudowy podstawowego modelu budynku i silnika tras.
- Wspólny opis pozycji powinien umożliwiać określenie kondygnacji, współrzędnych lub punktu nawigacyjnego, źródła, czasu ustalenia i dokładności, jeśli jest znana. Geometria mapy i sieci tras powinna mieć określony układ współrzędnych i skalę, umożliwiające późniejsze powiązanie z danymi pozycjonowania.
- Przyszłe aktualizacje pozycji mogą zasilać postęp na trasie i ponowne wyznaczanie drogi. Rejestrowanie historii ruchu jest odrębną funkcją od bieżącego pozycjonowania; pilotaż nie zbiera takiej historii, a późniejsze wdrożenie wymaga osobnego określenia celu i zasad przetwarzania danych.
- Gotowość do rozszerzeń oznacza wyraźny podział odpowiedzialności i zgodny model danych, a nie implementację integracji sprzętowych na zapas. Późniejsze funkcje będą wymagać dodatkowych modułów, a zależnie od wybranej technologii także aplikacji mobilnej lub infrastruktury w budynku.
- Hosting na Railway wymaga uwierzytelnienia administratora, HTTPS, trwałego przechowywania danych, kopii zapasowych i sprawdzenia odtwarzania. Projekt techniczny określi konfigurację usług, sposób przechowywania map i publikowanych pakietów oraz zasady wdrożeń i kontroli kosztów. Usypianie usług nie jest jeszcze uzgodnione.
- Hosting organizuje autorka; projekt nie zakłada korzystania z infrastruktury szpitala ani narzuconego przez szpital dostawcy. Zgoda na kody QR i publikację uproszczonych map całego szpitala jest potwierdzona, a trasy akceptuje autorka. Źródłowe plany techniczne pozostają materiałem do przygotowania map, a nie publicznym zasobem aplikacji.

## 10. Otwarte decyzje

Najważniejsze przed szczegółowym planem implementacji:

1. Po otrzymaniu planów: rozpoznać format i poziom szczegółowości oraz dobrać sposób przygotowania podkładów na reprezentatywnym przykładzie. Stan na 30 listopada 2026 r.: otrzymane plany parteru to wektorowe PDF-y; trzeba potwierdzić, czy odpowiadają stanowi obecnemu, i ocenić półautomatyczne wyodrębnienie ścian.
2. ~~Model różnic poziomów w obrębie jednej kondygnacji~~ — rozstrzygnięte 30 listopada 2026 r.: krawędzie stopni i pochylni oraz platforma jednego piętra (projekt techniczny, rozdział 15).
3. ~~Widoczność repozytorium GitHub~~ — rozstrzygnięte 30 listopada 2026 r.: repozytorium publiczne (projekt techniczny, rozdział 14).
4. Termin uruchomienia pilotażu i dokładny zakres budynku po otrzymaniu kompletu planów.

Do rozstrzygnięcia przed uruchomieniem: dokładna lista oddziałów i poradni, wejścia do szpitala, nazwy i numeracja kondygnacji, lista punktów startowych, urządzenia testowe, zasięg sieci oraz kryteria oceny testów.

## 11. Podstawa dokumentu

Ustalenia: rozmowa z użytkowniczką. Historyczne materiały porównawcze: „Navilo 2.0.pdf” oraz „Plan Rozwoju Aplikacji Nawigacji Wewnątrzbudynkowej.pdf”.

Opis produktu został zaakceptowany 29 października 2026 r. Kolejne kroki to rozstrzygnięcie otwartych decyzji technicznych, przygotowanie projektu technicznego oraz planu małych przyrostów dostosowanego do 6 godzin tygodniowo i terminu pilotażu (pierwotnie 11 grudnia 2026 r.; termin nieaktualny od 30 listopada 2026 r.). Format planów budynku zostanie rozpoznany po ich otrzymaniu i nie blokuje pozostałych decyzji technicznych.

Dokumenty uzupełniające: [projekt techniczny pilotażu](2026-10-29-navilo-technical-design.md) oraz [plan implementacji i kalendarz](../plans/2026-10-29-navilo-pilot.md), oba zaakceptowane 29 października 2026 r. Tego samego dnia, po przeglądzie architektury, użytkowniczka zatwierdziła trzy zmiany: odchudzenie zakresu kont i audytu na pilotaż (m.in. bez soft delete i resetu hasła e-mailem), duplikowanie piętra w edytorze oraz przechowywanie podkładów w PostgreSQL zamiast na wolumenie, a także pięć doprecyzowań technicznych, w tym punkt decyzyjny (pierwotnie 12 listopada, obecnie po zadaniu 7 planu) oparty na zmierzonym czasie przygotowania danych. Szczegóły w rozdziale 13 projektu technicznego. Do ustalenia pozostaje sposób realizacji. Szczegóły jawnie pozostawione do doprecyzowania nie zmieniają automatycznie zatwierdzonych wymagań PRD.

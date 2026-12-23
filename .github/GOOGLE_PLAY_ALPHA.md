# w drogę. 1.0 · Google Play Alpha i Bezpieczeństwo danych

Instrukcja dla właściciela aplikacji. Zakres kodu to kandydat PR #67 w repozytorium Traveller, commit `585605c` z poprawką emulatora i kod PR #66 z commita `2fb1b50`. Ekran Play Console i konfiguracja usług wymagają zatwierdzenia przez właściciela.

Sprawdzony AAB z przebiegu `51446481216` ma pakiet `pl.traveller.traveller`, `versionCode 6`, minSdk 24 i targetSdk 36. Scalony manifest zawiera `com.google.android.gms.permission.AD_ID` i nie ustawia własnej wartości `allowBackup`. Ta kompilacja ma włączone wyłącznie reklamy testowe i nie ma aktywnego klucza SDK RevenueCat. [Weryfikacja pobranego artefaktu](https://github.com/MikolajGolaa/traveller/actions/runs/51449378343)

## 1. Ustal zakres formularza

1. W Play Console wybierz pakiet `pl.traveller.traveller`, a następnie **Zasady i programy → Treść aplikacji → Bezpieczeństwo danych**. Nazwy pozycji interfejsu mogą się różnić zależnie od języka konsoli.
2. Zanotuj aktywne kompilacje na ścieżkach dystrybucji. Formularz ma obejmować praktyki aplikacji na tych ścieżkach, w tym działania SDK. Gdy w jednej wersji funkcja jest wyłączona, sprawdź, czy działa w innej wersji objętej deklaracją.
3. Dla kandydata Alpha workflow ustawia `TRAVELLER_PUBLIC_RELEASE=true` i `TRAVELLER_ADS_MODE=test`. Analiza ofert i backend tej analizy są wyłączone. AdMob może wysyłać żądania do oficjalnych jednostek testowych dopiero przy dozwolonym stanie konta i UMP. Tryb testowy omija pobranie przełączników z Remote Config. Tryb `live` korzysta z Remote Config. Interstitial jest domyślnie wyłączony i obecnie nie jest wywoływany w przepływie UI.
4. Sprawdź raporty `manifest.xml`, `bundle-validation.txt` i adnotacje kompilacji dla tego konkretnego AAB. Brak `TRAVELLER_REVENUECAT_ANDROID_SDK_KEY` wyłącza sesję RevenueCat w aplikacji. Wpisy dotyczące zakupu i historii zakupów należy dopasować do rzeczywiście dystrybuowanych wersji z aktywnym Premium. To samo dotyczy opcjonalnie skonfigurowanej usługi tras.

## 2. Pytania ogólne

- **Czy aplikacja zbiera lub udostępnia wymagane typy danych?** Wybierz **Tak**. Logowanie przesyła dane do Firebase, a żądania map i reklam angażują zewnętrzne usługi.
- **Szyfrowanie podczas przesyłania.** Kod używa HTTPS dla map, linków tras i kursów NBP, a manifest Androida ustawia `usesCleartextTraffic=false`. Opcjonalny routing wymaga HTTPS. Przed odpowiedzią „Tak” sprawdź wszystkie aktywne kompilacje, manifest końcowy, SDK, aktywne endpointy i ich przekierowania. Sam przegląd kodu aplikacji nie potwierdza wszystkich połączeń SDK. Do tego czasu pozostaw odpowiedź do weryfikacji.
- **Czy można utworzyć konto?** Tak. Obsługiwane są e-mail i hasło oraz logowanie kontem Google. Korzystanie z części Free jest dostępne bez konta.
- **Jak użytkownik żąda usunięcia konta i danych?** Podaj istniejący adres `https://mikolajgolaa.github.io/w-droge-legal/delete-account/`. Przed deklaracją sprawdź stronę z publicznej sieci i pełną procedurę na koncie testowym. W aplikacji ścieżka prowadzi przez **Profil → Informacje i pomoc → Usuń konto**. E-mail obsługuje żądania związane z danymi powiązanymi, także poza aplikacją. Kod usuwa konto Firebase po ponownym uwierzytelnieniu. Usunięcie rekordu RevenueCat jest osobną czynnością administracyjną. Potwierdź procedurę również dla konta z aktywną subskrypcją. Usunięcie konta nie anuluje płatności Google Play.
- **Czy przetwarzanie jest efemeryczne?** Dla konta, zakupów, identyfikatorów potrzebnych do działania SDK i zapisanych ustawień zgód przyjmij przechowywanie do czasu ustalenia konkretnego okresu i potwierdzenia praktyki dostawcy. Dla żądań map, kursów i innych usług oceń logowanie po stronie odbiorcy. Jednorazowe żądanie klienta nie dowodzi wyłącznie chwilowego przetwarzania.
- **Zbieranie a udostępnianie.** Zbieranie oznacza tu wysłanie danych z urządzenia, także przez SDK. Oceniaj osobno transfer do innego podmiotu. Wyjątki Google Play dla usługodawcy działającego na zlecenie i dla świadomego działania użytkownika stosuj po sprawdzeniu warunków oraz roli odbiorcy. Nie traktuj domeny Google ani SDK jako automatycznego zwolnienia z deklaracji. [Pomoc Google Play](https://support.google.com/googleplay/android-developer/answer/10787469)

## 3. Kategorie i cele do weryfikacji

| Kategoria formularza | Przepływ w aplikacji | Proponowany wpis i warunki |
| --- | --- | --- |
| Dane osobowe · adres e-mail | Rejestracja e-mail, Firebase Auth, kontakt zwrotny. Logowanie Google może udostępnić adres konta. | **Zbierane**, opcjonalne dla osoby korzystającej jako gość. Cele obejmują zarządzanie kontem i funkcje aplikacji. Ustal, czy doszedł cel bezpieczeństwa i jakie wyjątki od udostępniania stosuje dostawca. |
| Dane osobowe · imię i nazwisko | Profil może użyć nazwy z Firebase Auth, jeśli przekazuje ją konto Google. | Uwzględnij dla aktywnego logowania Google, jeśli nazwa faktycznie trafia do profilu Firebase. Opcjonalne. Cel to zarządzanie kontem. |
| Dane osobowe · identyfikatory użytkownika | Firebase nadaje UID. W aktywnym Premium ten sam UID trafia jako App User ID do RevenueCat. | **Zbierane** przy koncie, cele: zarządzanie kontem i obsługa funkcji Premium. Rozstrzygnij udostępnianie według konfiguracji i umów Firebase oraz RevenueCat. |
| Dane osobowe · inne informacje | E-mail i hasło trafiają do usługi uwierzytelniania podczas logowania lub rejestracji, a logowanie Google używa tokenu. | Sprawdź opis konkretnych danych uwierzytelniania w bieżącym formularzu i dokumentacji Firebase. Dane służą uwierzytelnieniu i bezpieczeństwu. Kod nie przekazuje hasła ani tokenu Google do RevenueCat i AdMob. |
| Dane finansowe · historia zakupów | Google Play obsługuje subskrypcję. W aktywnym Premium RevenueCat służy do sprawdzania uprawnienia, zakupu i przywracania. | **Zbierane** dla aktywnego Premium. Opcjonalne, cele: funkcje aplikacji i zarządzanie kontem. Ustal rolę RevenueCat i Google Play. Aplikacja nie przyjmuje numerów kart ani danych rachunku. |
| Identyfikatory urządzenia lub inne | AdMob może używać identyfikatora reklamowego lub innych identyfikatorów SDK. Remote Config w trybie `live` używa identyfikatora instalacji Firebase. RevenueCat pracuje z UID konta i ustawieniem ręcznego zbierania identyfikatorów urządzenia. | Uwzględnij aktywne SDK w danym zakresie dystrybucji. Dla SDK reklam sprawdź cele reklamy, pomiaru i przeciwdziałania nadużyciom. Remote Config służy funkcjonalności aplikacji. Ustal sposób zbierania, udostępniania i warunki opcjonalności niezależnie dla każdego SDK. |
| Lokalizacja · przybliżona | Reklamy i usługi sieciowe otrzymują adres IP w ramach połączenia. Dokumentacja AdMob przewiduje użycie IP do przybliżenia lokalizacji. | Uwzględnij dla aktywnego SDK reklam, jeśli odpowiada to jego deklaracji. Nie zaznaczaj precyzyjnej lokalizacji urządzenia na podstawie samych punktów na mapie. Kandydat nie prosi o GPS. Dobrowolne otwarcie mapy i współrzędne punktów wycieczki wymagają osobnej oceny według zasad formularza. |
| Aktywność w aplikacji · interakcje | AdMob może rejestrować wyświetlenia, kliknięcia i inne interakcje reklamowe. UMP obsługuje ustawienia prywatności. | Uwzględnij zakres danych reklamowych zgodnie z konfiguracją SDK. Cele obejmują reklamy, pomiar i bezpieczeństwo. UMP nie zastępuje deklaracji danych i nie przesądza o tym, że całe zbieranie jest opcjonalne. Sprawdź, co trafia do SDK przed i po decyzji użytkownika. |
| Informacje o aplikacji i wydajność · diagnostyka i raporty o awariach | AdMob może zbierać diagnostykę własnego SDK. Kod nie zawiera osobnej integracji Analytics ani Crashlytics. | Zweryfikuj diagnostykę i raporty o awariach oddzielnie. Brak Crashlytics nie rozstrzyga telemetrii z SDK. Cele według dokumentacji SDK, m.in. analiza i przeciwdziałanie nadużyciom. |
| Inne treści użytkownika | Planer, budżety, notatki i listy pakowania są zapisywane lokalnie. Eksport trasy do Google Maps przekazuje jej punkty po działaniu użytkownika. Opcjonalny routing sieciowy przekazuje punkty, jeśli skonfigurowano adres usługi. | Lokalnych zapisów nie zgłaszaj jako zbieranych wyłącznie z powodu lokalnego zapisu. Oddzielnie przeanalizuj systemowe kopie zapasowe Androida, trasę przekazywaną na zewnątrz oraz usługę routingu. |
| Uprawnienia i kategorie niedostępne w kodzie | Brak odczytu książki adresowej, SMS, mikrofonu, galerii czy GPS przez przeglądane funkcje. Zdjęcia w katalogu są zasobami aplikacji. | Nie zaznaczaj takich kategorii na podstawie samej obecności SDK. Skontroluj scalony manifest i przepływy wszystkich aktywnych wersji. |

### Pozostałe połączenia

- Kafelki OpenStreetMap są pobierane z `https://tile.openstreetmap.org` po włączeniu mapy. Zapytanie wskazuje obszar kafelka. Operator może otrzymać IP i nagłówki transmisji.
- Kursy walut są pobierane przez HTTPS z `api.nbp.pl`. Zapytanie o kurs nie zawiera adresu e-mail ani identyfikatora konta.
- Google Maps otrzymuje punkty przekazanej trasy, gdy użytkownik otworzy link. Uruchomienie zewnętrznych usług i stron odbywa się według ich zasad. Sprawdź wyjątek świadomego działania użytkownika dla tych konkretnych linków.
- Usługę Valhalla deklaruj tylko w kompilacjach z ustawionym `TRAVELLER_WALKING_ROUTER`. Aktualny workflow Alpha tej zmiennej nie przekazuje.
- Strony prawne działają jako publiczne strony GitHub Pages. Zgłoszenie użytkownika przez e-mail trafia do administratora poza aplikacją.

Dokumentacja i źródła techniczne · [Firebase i deklaracja danych](https://firebase.google.com/docs/android/play-data-disclosure) · [AdMob i deklaracja danych](https://developers.google.com/admob/android/privacy/play-data-disclosure) · [Google UMP](https://developers.google.com/admob/android/privacy) · [RevenueCat Android SDK](https://github.com/RevenueCat/purchases-android) · [Firebase Android SDK](https://github.com/firebase/firebase-android-sdk) · [Google Mobile Ads Flutter SDK](https://github.com/googleads/googleads-mobile-flutter).

## 4. Identyfikator reklamowy

1. Sprawdź **Treść aplikacji → Identyfikator reklamowy** niezależnie od deklaracji „Zawiera reklamy”. W artefakcie sprawdź, czy scalony manifest deklaruje `com.google.android.gms.permission.AD_ID`. SDK może dodać uprawnienie podczas scalania.
2. Dla tego kandydata z aktywnym SDK AdMob i potwierdzonym `AD_ID` przygotuj deklarację **Tak**. Zaznacz wyłącznie rzeczywiste cele. Zacznij od reklamy lub marketingu i sprawdź wskazówki dostawcy dotyczące pomiaru oraz przeciwdziałania nadużyciom.
3. Testowy identyfikator jednostki nie oznacza braku danych reklamowych. Jeżeli deklaracja ma brzmieć „Nie”, najpierw sprawdź aktywne kompilacje, faktyczny dostęp SDK do identyfikatora i zgodność manifestu z deklaracją.
4. Przed włączeniem produkcyjnych reklam potwierdź ustawienia ochrony użytkowników 16–17 lat i regionalne wymagania zgód. Kod nie pobiera daty urodzenia i nie ustawia znacznika wieku w wywołaniu UMP. Sam formularz UMP nie jest potwierdzeniem prawidłowej konfiguracji odnośnie niepełnoletnich.

[Identyfikator reklamowy Google Play](https://support.google.com/googleplay/android-developer/answer/6048248)

## 5. RevenueCat i konto recenzenta

1. Skonfiguruj aplikację Android `pl.traveller.traveller` w projekcie RevenueCat. Podłącz dane usługi Google Play przez formularz RevenueCat. Sprawdź uprawnienia do odczytu katalogu i weryfikacji transakcji. Dane dostępu usługi pozostają w panelu. Odczyt katalogu to osobny sprawdzian od weryfikacji transakcji.
2. Zaimportuj plany `premium:monthly` i `premium:yearly`, przypisz oba do uprawnienia `premium`, a w ofercie `default` dodaj pakiet miesięczny i roczny oraz ustaw ją jako **Current** dla konta testowego. Kod odczytuje `offerings.current`. Zweryfikuj również, czy reguły targetowania nie podstawiają innej oferty. Aplikacja wyświetla ceny z Google Play, planowane 19,99 zł i 149,99 zł.
3. Ustaw publiczny klucz SDK Android w zmiennej repozytorium `TRAVELLER_REVENUECAT_ANDROID_SDK_KEY` i uruchom nową kompilację. AAB bez tej zmiennej nie pozwoli odczytać ani odblokować Premium. Nie dodawaj prywatnych kluczy do aplikacji.
4. Załóż dedykowane konto recenzenta w Firebase i ustal jego rzeczywisty UID. W RevenueCat odszukaj **wyłącznie ten UID**. Jeśli projekt pozwala nadać uprawnienie promocyjne, wybierz uprawnienie `premium` z konkretną datą wygaśnięcia, obejmującą okres recenzji. Kod odrzuca uprawnienie bez daty wygaśnięcia i wymaga zweryfikowanej odpowiedzi SDK. Sprawdź więc dostęp po logowaniu, zamknięciu i ponownym uruchomieniu, a po wylogowaniu potwierdź ponowne zablokowanie.
5. Aktualizuj dane dostępu recenzenta w Play Console po sprawdzeniu rzeczywistego zachowania. Nie deklaruj odblokowanego Premium przed testem. Przekaż instrukcje i dane dedykowanego konta tylko przez **Dostęp do aplikacji** w Play Console. Przetestuj przywrócenie i cofnięcie dostępu w Google Play z kontem testowym licencji, bez wykonywania realnego zakupu.
6. Przy zamkniętych testach potwierdź także odciski certyfikatu **podpisywania aplikacji przez Google Play** w Firebase. Certyfikat APK do ręcznej instalacji i certyfikat przesyłania AAB nie zastępują odcisków certyfikatu użytego do instalacji z Play.

[RevenueCat i Google Play](https://www.revenuecat.com/docs/platform-resources/google-play) · [Czasowe uprawnienia promocyjne](https://www.revenuecat.com/docs/customers/customer-profile)

## 6. Kontrola przed wypuszczeniem Alpha

- Porównaj `versionCode` AAB z numerami użytymi już w Play Console. W razie kolizji ustaw wyższy `TRAVELLER_PLAY_VERSION_CODE` i zbuduj ponownie.
- Sprawdź podpis klucza przesyłania, pakiet, wyrównanie 16 KiB, test emulatora i test na urządzeniu. Zanotuj rewizję i przebieg CI.
- Opublikuj zatwierdzone strony prywatności i usuwania konta, sprawdź je z publicznej sieci oraz wstaw istniejące adresy w Play Console i aplikacji.
- Uzupełnij Bezpieczeństwo danych i deklarację identyfikatora reklamowego. Zweryfikuj wcześniej uzupełnione pola reklam, dostępu, grup wiekowych i oceny treści z właściwym zakresem kompilacji.
- Ustaw zweryfikowane instrukcje dostępu recenzenta. Rozwiąż kwestie Premium opisane wyżej przed deklarowaniem recenzentowi działającego dostępu.
- Sprawdź Play App Signing, listę testerów, komunikaty walidatora Play Console i zakres zamkniętej ścieżki. Dopiero po zatwierdzeniu właściciela rozpocznij udostępnienie testerom.

## 7. Kolejność integracji PR-ów

Gałąź PR #67 zawiera w historii głowy wszystkich PR-ów z poniższego łańcucha. Zależności ustalono z rzeczywistych relacji head/base oraz sprawdzono w Git. Po zatwierdzeniu scalaj od najgłębszego PR do głównego, metodą **Create a merge commit**. Każdy krok przenosi kompletną wersję o poziom wyżej.

```text
#67 → #66 → #62 → #61 → #60 → #59 → #58 → #57 → #56
    → #55 → #54 → #53 → #52 → #51 → #50 → #49 → #48
    → #47 → #46 → #45 → #44 → #43 → main
```

- Przed każdym krokiem zweryfikuj aktualną bazę, brak konfliktów i wymagane kontrole. PR #63–#65 są już scalone w łańcuchu, a #42 jest osobny.
- Przed rozpoczęciem porównaj drzewo plików po scaleniu z drzewem aktualnego kandydata Alpha. Przy braku dodatkowych zmian w bazach drzewa powinny być identyczne. Gdy drzewo się zmieni, uruchom ponownie kontrole wydania na rzeczywistej rewizji.
- Historyczne przebiegi #53 i #61 zawierają czerwone kontrole. Ustal ich obowiązywanie według ochrony gałęzi i aktualnych wyników. Ostatnie wyniki kandydata nie zastępują automatycznie wymaganych kontroli GitHub.
- PR #1 w `w-droge-legal` jest niezależny. Zatwierdź i opublikuj dokumenty przed udostępnieniem aplikacji testerom.

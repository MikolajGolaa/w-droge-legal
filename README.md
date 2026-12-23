# w drogę. · strony prawne

Projekt dokumentów do zatwierdzenia przed udostępnieniem bety. Wersja opiera się na przeglądzie kodu aplikacji i projektowanej konfiguracji reklam. Dane administratora potwierdził właściciel aplikacji.

Przed publikacją administrator powinien potwierdzić:

- podstawę prawną dla konta, subskrypcji, obsługi żądań, reklam i diagnostyki oraz warunki ich stosowania;
- dostawców i ich role na podstawie umów oraz konfiguracji produkcyjnej, w tym rzeczywiście używane usługi map i routingu;
- okresy przechowywania kont i kopii zapasowych, danych Firebase, danych rozliczeniowych Google Play i RevenueCat, korespondencji oraz danych SDK;
- kraje przetwarzania, ewentualne transfery poza EOG i zabezpieczenia transferów;
- działającą procedurę weryfikacji żądania z e-maila, usuwania danych zakupowych RevenueCat i obsługi wyjątków retencji;
- ustawienia komunikatów i dostawców AdMob UMP, rzeczywiste kategorie danych SDK oraz deklaracje Data Safety i identyfikatora reklamowego w Play Console;
- zgodność danych kontaktowych z art. 13 ust. 1 lit. a RODO. Dokument wskazuje osobę fizyczną i skrzynkę do obsługi praw. Sprawdź osobno, czy przy płatnej usłudze obowiązują dodatkowe informacje o dostawcy, w tym adres do kontaktu lub reklamacji, i czy mają zastosowanie dane inspektora ochrony danych z art. 13 ust. 1 lit. b. [Rozporządzenie (UE) 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj?locale=pl)

Po zatwierdzeniu polityki, konfiguracji i przepływów należy usunąć oznaczenie projektu oraz dodać datę wejścia dokumentu w życie.

## Propozycje do zatwierdzenia przez administratora

| Obszar | Propozycja i dane do potwierdzenia |
| --- | --- |
| Konto, płatności i dostęp | Rozważyć art. 6 ust. 1 lit. b RODO dla danych niezbędnych do realizacji żądanej usługi konta lub subskrypcji. Potwierdzić, które funkcje wymagają konta, a które pozostają dostępne dla gościa. Ustalić obowiązki związane z rozliczeniami przed wskazaniem lit. c i właściwego przepisu. |
| Zgłoszenia i bezpieczeństwo | Obsługę żądań wynikających z RODO powiązać z właściwym obowiązkiem prawnym. Dla ochrony przed nadużyciami i obsługi roszczeń rozważyć lit. f po wskazaniu interesu oraz udokumentowaniu oceny. Ustalić odrębnie cel i retencję korespondencji pomocy. |
| Reklamy i zgody | Tam, gdzie wymagana jest zgoda, oprzeć operacje na zgodzie i zachować możliwość jej wycofania w UMP. Przed włączeniem produkcyjnych reklam potwierdzić dostawców, ustawienia regionalne i postępowanie wobec odbiorców 16–17 lat. Sprawdzić wymagania dotyczące reklamy spersonalizowanej, pomiaru, ustawień SDK i danych przetwarzanych przed zgodą. |
| Odbiorcy i transfery | Sprawdzić konkretne podmioty w umowach Firebase, Google Play, RevenueCat i AdMob. Ustalić, przy których operacjach działają na zlecenie, a przy których we własnym zakresie. Potwierdzić też dostawców map i kursów, GitHub Pages oraz obsługę skrzynki e-mail. Dopiero po ustaleniu miejsc przetwarzania wskazać mechanizm transferu, jego podstawę i sposób uzyskania informacji o zabezpieczeniach. |
| Przechowywanie | Przyjąć do rozważenia utrzymywanie konta przez okres korzystania z usługi aż do usunięcia. Osobno ustalić okresy lub kryteria dla kopii zapasowych, logów i diagnostyki, zgód, korespondencji oraz danych rozliczeniowych. Potwierdzić pozostałą retencję u dostawców i wyjątki przewidziane prawem. |
| Usuwanie konta i danych | Przetestować pełną ścieżkę na dedykowanym koncie. Ustalić, jak administrator ma rejestrować wniosek i identyfikować rekord RevenueCat na podstawie właściwego UID nawet po usunięciu Firebase. Ustalić, jak obsłużyć powiązane dane bez dodatkowego wniosku wymagającego od użytkownika dostępu do skasowanego konta. Potwierdzić dane zachowywane przez Google Play, wymagane prawem wyjątki i zakres danych lokalnych oraz systemowych kopii Androida. |
| Dane administratora i data | Tożsamość administratora i e-mail potwierdził właściciel. Ustalić, czy wymagany jest dodatkowy kontakt dla usług płatnych lub dane inspektora ochrony danych. Przed publikacją wskazać datę wejścia polityki w życie oraz zweryfikować pełność informacji z art. 13 RODO, w tym właściwy organ nadzorczy i sposób kontaktu w sprawie praw. |

[Instrukcja Google Play Alpha i Bezpieczeństwo danych](.github/GOOGLE_PLAY_ALPHA.md)

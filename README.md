# Bozon

**Bozon** to aplikacja na iPhone'a, która blokuje niechciane połączenia i SMS-y w Polsce. Pokazuje też ostrzeżenia o oszustwach w sieci, zmiany w prawie i komunikaty o wycofanych produktach.

Głównym modułem jest **Spam Blocker**. Korzysta z codziennie aktualizowanej bazy numerów zgłaszanych jako telemarketing, oferty handlowe i inne niechciane połączenia. Ty wybierasz, które kategorie blokować, a pojedyncze numery możesz zablokować albo przepuścić ręcznie.

<p align="center">
  <img src="screenshots/bozon-ciemny.png" width="240" alt="Ekran główny Bozon, motyw Ciemny">
  <img src="screenshots/spam-blocker-cyber.png" width="240" alt="Spam Blocker, motyw Cyber">
  <img src="screenshots/cyberostrzezenia-jasny.png" width="240" alt="Cyberostrzeżenia, motyw Jasny">
</p>

## Pobierz

**[Bozon 0.28.4 (71) – wydanie na GitHubie](https://github.com/bryn1u/bozon-spamblocker-pub/releases/latest)** z plikiem `.ipa` i zrzutami ekranu

Bezpośredni link do pliku: [Bozon-0.28.4-71.ipa](https://github.com/bryn1u/bozon-spamblocker-pub/raw/main/release/Bozon-0.28.4-71.ipa) (9,9 MB)

SHA-256: `01872869c3c321a6deff84b2dc990d1c0ea12ef5b7647a38dace51d43efd33ce`

Wymagania: iPhone z **iOS 27** lub nowszym.

Aplikacji nie ma jeszcze w App Store. Plik `.ipa` nie jest podpisany przez Apple. Przed instalacją podpisujesz go własnym Apple ID, a instrukcja jest [niżej](#instalacja).

## Co potrafi

### Spam Blocker – połączenia

- **Kategorie numerów:** Telemarketing, Oferty, Banki, Kurierzy i Nieprzypisane. Każdą włączasz lub wyłączasz osobno. Domyślnie blokowane są Telemarketing, Oferty i Nieprzypisane.
- **Siła zgłoszeń w „Nieprzypisanych”:** Słabe, Średnie i Silne. Słabe zgłoszenia mogą dotyczyć połączeń, na które czekasz, więc każdy poziom można wyłączyć.
- **Twoje numery:** zablokujesz dowolny numer ręcznie, wpisując go albo wklejając. Prywatna lista zostaje na telefonie.
- **„Nie blokuj”:** wyjątek dla numeru z bazy, który chcesz odbierać.
- **Blokowanie z arkusza „Udostępnij”:** udostępnij wizytówkę lub tekst z numerem do aplikacji Bozon, a numer trafi na listę blokad.
- **Zgłoś numer:** wyślij numer z rodzajem połączenia i krótkim opisem do weryfikacji. Zgłoszenie nie blokuje numeru od razu.
- **Lista zablokowanych numerów** z wyszukiwarką i stanem bazy: data ostatniej aktualizacji oraz informacja, czy iOS korzysta z listy.

### Filtr SMS

Prywatna lista nadawców, których wiadomości trafiają do folderu z odfiltrowanymi. Możesz dodać nazwę albo numer i cofnąć usunięcie. Filtr działa po wybraniu go w ustawieniach Wiadomości.

### Cyberostrzeżenia, prawo i produkty

- **Cyberostrzeżenia:** komunikaty CERT Polska o oszustwach, phishingu i zagrożeniach, z poziomem ryzyka i krótkim opisem.
- **Prawo:** nowe akty prawne z datą ogłoszenia i wejścia w życie.
- **Produkty:** komunikaty GIS i UOKiK o wycofanych produktach, z listą partii i zaleceniami.
- Wybierasz tematy, odbiorców (osoby prywatne, firmy) i poziomy ryzyka. Wpisy możesz zapisać i czytać bez internetu.
- Opcjonalne powiadomienia o nowych wpisach, z wyborem ważności.

### Wygląd i język

- Trzy motywy: **Jasny**, **Ciemny** i **Cyber**.
- Ekran główny z widżetami modułów. Kolejność i zawartość zmienisz w „Edytuj”.
- Siedem języków: polski, angielski, ukraiński, włoski, niemiecki, francuski i hindi.

## Zrzuty ekranu

Ekran Bozon i Spam Blocker pokazują dane przykładowe (oznaczenie DEMO). Pozostałe ekrany pokazują prawdziwe wpisy pobrane z serwera 1 grudnia 2026 r.

| Bozon | Spam Blocker | Cyberostrzeżenia |
|:---:|:---:|:---:|
| <img src="screenshots/bozon-jasny.png" width="230" alt="Bozon, motyw Jasny"> | <img src="screenshots/spam-blocker-jasny.png" width="230" alt="Spam Blocker, motyw Jasny"> | <img src="screenshots/cyberostrzezenia-jasny.png" width="230" alt="Cyberostrzeżenia, motyw Jasny"> |
| <img src="screenshots/bozon-ciemny.png" width="230" alt="Bozon, motyw Ciemny"> | <img src="screenshots/spam-blocker-ciemny.png" width="230" alt="Spam Blocker, motyw Ciemny"> | <img src="screenshots/cyberostrzezenia-ciemny.png" width="230" alt="Cyberostrzeżenia, motyw Ciemny"> |
| <img src="screenshots/bozon-cyber.png" width="230" alt="Bozon, motyw Cyber"> | <img src="screenshots/spam-blocker-cyber.png" width="230" alt="Spam Blocker, motyw Cyber"> | <img src="screenshots/cyberostrzezenia-cyber.png" width="230" alt="Cyberostrzeżenia, motyw Cyber"> |

| Ostrzeżenie | Zmiany w prawie | Akt prawny |
|:---:|:---:|:---:|
| <img src="screenshots/ostrzezenie-szczegoly-ciemny.png" width="230" alt="Szczegóły cyberostrzeżenia"> | <img src="screenshots/prawo-cyber.png" width="230" alt="Zmiany w prawie"> | <img src="screenshots/prawo-szczegoly-jasny.png" width="230" alt="Szczegóły aktu prawnego"> |

| Wycofane produkty | Komunikat o produkcie | Wygląd |
|:---:|:---:|:---:|
| <img src="screenshots/produkty-jasny.png" width="230" alt="Wycofane produkty"> | <img src="screenshots/produkt-szczegoly-ciemny.png" width="230" alt="Szczegóły komunikatu o produkcie"> | <img src="screenshots/wyglad-cyber.png" width="230" alt="Wybór motywu"> |

| Zgłoś numer | Edycja ekranu Bozon |
|:---:|:---:|
| <img src="screenshots/zglos-numer-jasny.png" width="230" alt="Formularz zgłoszenia numeru"> | <img src="screenshots/edycja-pulpitu-ciemny.png" width="230" alt="Edycja widżetów na ekranie Bozon"> |

## Instalacja

Plik `.ipa` trzeba podpisać własnym Apple ID. Wystarczy bezpłatne konto Apple. Najprościej zrobić to programem **Sideloadly** (Windows i macOS) albo **AltStore**.

1. Pobierz plik `Bozon-0.28.4-71.ipa` z [wydania](https://github.com/bryn1u/bozon-spamblocker-pub/releases/latest).
2. Podłącz iPhone'a kablem do komputera i odblokuj go.
3. W Sideloadly albo AltStore wybierz plik `.ipa`, zaloguj się swoim Apple ID i zainstaluj aplikację.
4. Na iPhonie włącz **Tryb dewelopera** (Ustawienia → Prywatność i ochrona → Tryb dewelopera) i uruchom telefon ponownie, jeśli iOS o to poprosi.
5. Zaufaj swojemu certyfikatowi: Ustawienia → Ogólne → VPN i urządzenia zarządzane → Twój Apple ID → Zaufaj.

Przy bezpłatnym Apple ID aplikacja działa 7 dni. Potem zainstaluj ją ponownie tym samym programem. Twoje ustawienia i lista numerów zostaną.

### Po instalacji

1. Otwórz Bozon. Aplikacja pobierze bazę numerów.
2. Włącz blokowanie: **Ustawienia → Aplikacje → Telefon → Blokowanie połączeń i identyfikacja → Spam Blocker**.
3. Jeśli chcesz filtrować SMS-y: **Ustawienia → Aplikacje → Wiadomości → filtrowanie nieznanych nadawców → Spam Blocker SMS**.
4. W zakładce Spam Blocker wybierz kategorie, które chcesz blokować.

## Jak to działa

- Baza numerów jest aktualizowana na serwerze codziennie. Aplikacja sprawdza nową wersję przy otwarciu, najwyżej co 6 godzin, oraz po stuknięciu „Sprawdź aktualizacje”.
- Każda paczka numerów jest podpisana cyfrowo. Aplikacja sprawdza podpis i datę ważności, zanim cokolwiek zainstaluje. Gdy coś się nie zgadza, zostaje poprzednia lista.
- Listę blokad buduje telefon. iOS blokuje połączenia przez systemowy mechanizm Call Directory, bez udziału internetu w chwili połączenia.

## Prywatność

- Aplikacja nie wysyła kontaktów, historii połączeń ani treści SMS-ów.
- Twoja prywatna lista numerów i filtr SMS zostają na telefonie.
- Aplikacja łączy się tylko z serwerem aktualizacji `updates.blokujspam.pl`. Nie ma reklam, kont ani telemetrii.
- Wysyłasz tylko to, co sam zgłosisz przez „Zgłoś numer”.

Polityka prywatności i regulamin: [blokujspam.pl/prywatnosc](https://blokujspam.pl/prywatnosc/), [blokujspam.pl/regulamin](https://blokujspam.pl/regulamin/).

## Ograniczenia iOS

- iOS nie podaje aplikacjom liczby zablokowanych połączeń, więc Bozon jej nie pokazuje.
- Numery zapisane w Kontaktach nie są blokowane.
- Jeśli zadzwonisz z iPhone'a na numer z listy, iOS może przestać blokować ten numer, dopóki połączenie jest w „Ostatnich”.
- Filtr SMS obejmuje wiadomości od nieznanych nadawców. iOS nie pozwala filtrować iMessage ani automatycznie usuwać SMS-ów.
- Przy numerze widać kategorię i, jeśli jest, krótki opis połączenia. Komentarz o numerze nie przesądza, kto jest jego właścicielem.

## Strona

Wyszukiwarka numerów, komentarze i Cyberostrzeżenia są też na stronie **[blokujspam.pl](https://blokujspam.pl/)**.

## In English

**Bozon** is an iPhone app that blocks unwanted calls and text messages in Poland. You choose which categories to block (telemarketing, offers, banks, couriers, unassigned), add your own numbers and exceptions, and filter SMS senders. It also shows CERT Polska cyber alerts, new Polish laws and product recalls. Themes: Light, Dark and Cyber. Languages: Polish, English, Ukrainian, Italian, German, French and Hindi.

Requires iOS 27 or later. Download `Bozon-0.28.4-71.ipa` from the [latest release](https://github.com/bryn1u/bozon-spamblocker-pub/releases/latest) and install it with your own Apple ID using Sideloadly or AltStore (with a free Apple ID the app has to be reinstalled every 7 days). Then enable blocking in Settings → Apps → Phone → Call Blocking & Identification → Spam Blocker.

---

Kod źródłowy aplikacji nie jest publiczny. Wszelkie prawa zastrzeżone.

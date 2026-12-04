# Polityka prywatności Vela

**Data wejścia w życie:** 4 grudnia 2026 r.
**Dotyczy:** Vela dla systemu Windows, usługi Vela AI, z której korzysta aplikacja, oraz naszej strony internetowej
vela.ferrate.app.

English version: [Privacy Policy](https://github.com/ravenflake/vela-releases/blob/main/PRIVACY.md)

## Podsumowanie

- **Większość danych przechowywanych przez Vela nigdy nie opuszcza Twojego komputera.** Ustawienia, historia schowka,
  notatki, fragmenty tekstu (snippets), szybkie odnośniki (quicklinks), czaty AI, kopie zapasowe i logi pozostają na
  tym komputerze. Nie mamy do nich wglądu. Historia schowka jest szyfrowana dla Twojego konta Windows, chyba że to
  wyłączysz.
- **Nie ma kont użytkowników.** Vela nie prosi o Twoje imię i nazwisko ani o adres e-mail. (Gdy Vela Pro
  będzie w sprzedaży: jeżeli ją kupisz, płatność obsługuje Paddle jako sprzedawca (merchant of record); nasz serwer
  licencji przechowuje Twój klucz licencyjny i adres e-mail wyłącznie jako skróty z kluczem, a komputery objęte
  licencją – pod ich pseudonimowymi identyfikatorami urządzeń. Odczytuje Twój adres e-mail z Paddle wyłącznie po to,
  aby wysłać klucz i powiadomienia o Twojej subskrypcji przewidziane w Warunkach sprzedaży.)
- **Vela AI przesyła Twoje zapytania do Anthropic.** Gdy korzystasz z funkcji AI, Twój prompt (polecenie), Twoje
  załączniki oraz treści odczytane przez narzędzia AI trafiają przez nasz serwer do firmy Anthropic, która obsługuje
  modele Claude. Nasz serwer nie przechowuje promptów ani odpowiedzi.
- **Twoje własne klucze AI pozostają na Twoim komputerze.** W Vela Pro możesz korzystać z własnego klucza API od
  Anthropic lub usługi zgodnej z OpenAI albo z modeli lokalnych przez Ollama. Klucze są przechowywane na Twoim
  komputerze w postaci zaszyfrowanej i nigdy nie są do nas wysyłane. Te zapytania trafiają bezpośrednio z Twojego
  komputera do wybranego przez Ciebie dostawcy, na podstawie Twojej umowy z nim. Nigdy nie otrzymujemy ich treści ani
  Twoich kluczy.
- **Nasz serwer rozpoznaje ten komputer wyłącznie po pseudonimowym identyfikatorze urządzenia**, a nie po Twoim
  imieniu i nazwisku, i prowadzi ewidencję jego kredytów. Twój adres IP jest wykorzystywany wyłącznie w postaci skrótu
  (hash), w celu zapobiegania nadużyciom. Możesz usunąć rekord tego komputera za pomocą funkcji **Delete My Vela AI
  Data** (Usuń moje dane Vela AI); jest on też usuwany automatycznie po 12 miesiącach bez korzystania z Vela AI.
- **Anonimowe statystyki użytkowania są wyłączone, dopóki ich nie włączysz.** Jeżeli je włączysz, Vela raz dziennie
  wysyła liczniki, np. ile razy użyto funkcji Clipboard History (historia schowka), bez identyfikatora i bez treści.
  Vela pyta o nie na ekranie Welcome (ekran powitalny) i, jeżeli nie udzielisz odpowiedzi, jeszcze raz po kilku dniach
  korzystania. W każdej chwili możesz je włączyć lub wyłączyć w Settings → Privacy (Ustawienia → Prywatność).
- **Nasza strona internetowa nie używa plików cookie ani narzędzi analitycznych.** (Gdy strona zostanie
  uruchomiona.) Dostarcza ją Cloudflare, a kasa Paddle wczytuje się dopiero wtedy, gdy zdecydujesz się na zakup.
- **Przysługują Ci prawa wynikające z RODO** (rozporządzenia Parlamentu Europejskiego i Rady (UE) 2016/679 – ogólnego
  rozporządzenia o ochronie danych), w tym prawo dostępu do danych, ich usunięcia i wniesienia sprzeciwu. Napisz na
  adres **contact@ferrate.app**.

## Kim jesteśmy

Vela jest wydawana przez **Marcina Wojtyniaka, prowadzącego działalność pod nazwą Ferrate**, twórcę oprogramowania z
Polski, który jest administratorem Twoich danych osobowych. W sprawach dotyczących prywatności i w razie pytań pisz na
adres **contact@ferrate.app**. Nie wyznaczyliśmy inspektora ochrony danych.

W niniejszej polityce „my” i „nas” oznaczają Marcina Wojtyniaka, prowadzącego działalność pod nazwą Ferrate. „Vela”
oznacza aplikację Vela dla systemu Windows. „Vela AI” oznacza usługę AI, z której korzysta Vela, prowadzoną przez nas w infrastrukturze Cloudflare i opartą na modelach
Claude firmy Anthropic.

## Co pozostaje na Twoim komputerze

Vela przechowuje swoje dane w folderze `%APPDATA%\Vela` na Twoim komputerze:

- ustawienia i skróty (shortcuts);
- to, co otwierasz z paska wyszukiwania (aplikacje, polecenia, ustawienia i pliki), oraz to, co wpisano, aby to znaleźć,
  aby częściej używane wyniki pojawiały się wyżej;
- historię schowka, jeżeli ją włączysz (do tego czasu jest wyłączona);
- notatki, fragmenty tekstu i szybkie odnośniki;
- czaty AI i ich załączniki;
- w Vela Pro klucze API i adresy serwerów Twoich własnych dostawców AI;
- automatyczne kopie zapasowe swojej bazy danych;
- zainstalowane przez Ciebie rozszerzenia, ich ustawienia i dane;
- ostatnie prognozy pogody dla zaokrąglonych współrzędnych miejsc, dla których sprawdzano pogodę;
- pliki logów, z których Vela usuwa ścieżki, nazwy użytkowników i komputerów, adresy e-mail, klucze i długie liczby.

Dane te nie są szyfrowane, z wyjątkiem haseł, kluczy i tokenów (takich jak hasła rozszerzeń, dane uwierzytelniające
serwerów MCP, klucze API Twoich własnych dostawców AI i token urządzenia Vela AI), które system Windows szyfruje dla
Twojego konta użytkownika (Windows Data Protection). Pozostałe dane może
odczytać każdy, kto może zalogować się na tym komputerze jako Ty, oraz każdy uruchomiony przez Ciebie program.
Wykonane przez Ciebie eksporty są zapisywane we wskazanym przez Ciebie miejscu. Nie otrzymujemy żadnych z tych danych,
chyba że prześlesz je do Vela AI.

Historia schowka również jest szyfrowana, dopóki włączone jest ustawienie Settings → Clipboard History → Encrypt
Clipboard History (domyślnie jest włączone): jej tekst, tytuły, tekst rozpoznany na obrazach, aplikacje, z których
kopiowano, listy plików i obrazy są szyfrowane kluczem, który Windows Data Protection wiąże z Twoim kontem
użytkownika; dotyczy to także ich kopii w kopiach zapasowych Vela. Chroni to historię przed innymi kontami Windows na
tym komputerze, przed osobą, która ma kopię folderu danych lub kopii zapasowej, oraz przed odczytem dysku na innym
komputerze. Nie chroni jej przed Tobą, przed każdym, kto może zalogować się jako Ty, ani przed programami działającymi
na Twoim koncie, które mogą poprosić system Windows o odszyfrowanie danych tak jak Vela. Bez szyfrowania Vela
przechowuje to, czego potrzebuje do porządkowania historii: kiedy każdy wpis skopiowano i użyto, jego rodzaj i rozmiar
oraz to, czy jest przypięty. Jeżeli Windows Data Protection nie jest dostępne na tym komputerze, Vela przechowuje
historię schowka bez szyfrowania i informuje o tym w ustawieniach. Eksporty obejmujące historię schowka zawierają ją
w postaci odszyfrowanej.

Podczas odinstalowywania Vela możesz zdecydować o usunięciu tego folderu. Możesz go też w każdej chwili usunąć
samodzielnie.

## Co opuszcza Twój komputer

| Jakie dane | Odbiorca | Kiedy | Cel i podstawa prawna |
|---|---|---|---|
| Zapytania do Vela AI: prompty, załączniki, wyniki działania narzędzi, wyszukiwania w internecie | Nasz serwer, a następnie Anthropic | Gdy korzystasz z funkcji AI oraz w godzinach ustawionych dla zaplanowanego zadania | Udzielenie odpowiedzi na Twoje zapytanie (wykonanie umowy, art. 6 ust. 1 lit. b RODO) |
| W Vela Pro zapytania z Twoim własnym kluczem lub do modelu lokalnego: prompty, załączniki, wyniki działania narzędzi oraz Twój klucz API | Wybrany przez Ciebie dostawca (Anthropic, usługa zgodna z OpenAI lub Ollama na Twoim komputerze albo w Twojej sieci), bezpośrednio; nigdy nasz serwer | Gdy korzystasz z jego modelu, zapisujesz lub sprawdzasz jego klucz albo pobierasz listę jego modeli | Przetwarzanie przez Twojego dostawcę na podstawie Twojej umowy z nim; my nie otrzymujemy żadnych z tych danych |
| W funkcji Screen Awareness: zrzut ekranu okna, o które pytasz, zaznaczony w nim tekst oraz nazwa aplikacji i tytuł okna | Nasz serwer, a następnie Anthropic (przy Twoim własnym kluczu bezpośrednio ten dostawca, jak w wierszu powyżej) | Tylko gdy użyjesz Ask About the Focused Window, a potem wyślesz wiadomość; nigdy wcześniej | Udzielenie odpowiedzi na Twoje zapytanie (wykonanie umowy, art. 6 ust. 1 lit. b RODO) |
| Identyfikator urządzenia, wersja aplikacji, numer kompilacji systemu Windows | Nasz serwer | Gdy ten komputer po raz pierwszy korzysta z Vela AI lub wyświetla swoje saldo | Przyznanie temu komputerowi własnej puli kredytów (wykonanie umowy, art. 6 ust. 1 lit. b RODO) |
| Token urządzenia i wersja aplikacji | Nasz serwer | Przy każdym zapytaniu do Vela AI oraz przy wyświetlaniu salda | Ustalenie, która pula kredytów jest przypisana do tego komputera, i zapewnienie działania Vela AI z tą wersją (wykonanie umowy, art. 6 ust. 1 lit. b RODO) |
| Adres IP, wykorzystywany wyłącznie w postaci skrótu | Nasz serwer | Przy każdym zapytaniu do Vela AI i każdym sprawdzeniu pogody | Zapobieganie nadużyciom bezpłatnych kredytów i usługi pogodowej (prawnie uzasadniony interes, art. 6 ust. 1 lit. f RODO) |
| Skróty identyfikatorów urządzeń, znaczniki czasu odrzuconych zapytań, blokady i wstrzymania | Nasz serwer, wysyłane do nas e-maile z alertami | Podczas korzystania z Vela AI | Egzekwowanie limitów Vela AI i Usage Policy firmy Anthropic oraz zapewnienie bezpieczeństwa usługi (prawnie uzasadniony interes, art. 6 ust. 1 lit. f RODO) |
| Gdy Vela Pro będzie w sprzedaży: Twój klucz licencyjny, identyfikator urządzenia, wersja aplikacji i kompilacja Windows, a następnie token licencji | Nasz serwer licencji | Przy aktywacji klucza, następnie mniej więcej raz dziennie oraz gdy Settings → Account wyświetla lub usuwa komputery | Świadczenie kupionej subskrypcji Pro (umowa, art. 6 ust. 1 lit. b RODO) |
| Gdy Vela Pro będzie w sprzedaży: imię i nazwisko, e-mail, kraj, dane płatności, NIP | Paddle, sprzedawca (merchant of record) | Przy zakupie Vela Pro | Własne cele Paddle, zgodnie z jego polityką prywatności; my otrzymujemy identyfikatory, status i daty subskrypcji oraz odczytujemy Twój e-mail, gdy wysyłamy klucz lub powiadomienie o Twojej subskrypcji (umowa, art. 6 ust. 1 lit. b RODO; obowiązek prawny, art. 6 ust. 1 lit. c RODO, w przypadku powiadomień wymaganych przez prawo) |
| Twój adres IP i standardowe dane żądania, gdy odwiedzasz vela.ferrate.app | Cloudflare, który hostuje stronę | Przy każdym otwarciu strony | Dostarczanie strony i jej ochrona (prawnie uzasadniony interes, art. 6 ust. 1 lit. f RODO) |
| Na stronie internetowej Twój adres IP i standardowe dane żądania, a następnie dane wpisane w kasie | Paddle (skrypt kasy i kasa) | Gdy klikniesz Subscribe na stronie z cenami albo otworzysz link do płatności od Paddle | Własne cele Paddle jako sprzedawcy (merchant of record), zgodnie z jego polityką prywatności |
| Losowy kod odbioru i identyfikator transakcji Paddle, przechowywane w karcie przeglądarki ze stroną potwierdzenia zakupu | Nasz serwer licencji | Zaraz po zapłacie, do wyświetlenia klucza (najwyżej przez minutę) | Pokazanie Ci nowego klucza licencyjnego (umowa, art. 6 ust. 1 lit. b RODO) |
| Adres e-mail wpisany na stronie Resend Key | Nasz serwer licencji | Gdy wyślesz formularz | Wysłanie e-mailem nowego klucza na adres, z którego kupiono licencję (umowa, art. 6 ust. 1 lit. b RODO) |
| Anonimowe statystyki użytkowania | Nasz serwer (Cloudflare Workers Analytics Engine) | Raz dziennie, tylko jeżeli je włączysz | Ustalenie, z których funkcji korzystają użytkownicy, czy nadal korzystają z Vela i co nie działa. Zliczanie na Twoim komputerze i wysyłanie wyników zliczania wymagają Twojej zgody (art. 5 ust. 3 dyrektywy 2002/58/WE o prywatności i łączności elektronicznej; w Polsce art. 399 ustawy z dnia 12 lipca 2024 r. – Prawo komunikacji elektronicznej). Raporty są anonimowe, więc po ich otrzymaniu nie stanowią danych osobowych |
| Sprawdzanie dostępności i pobieranie aktualizacji | GitHub | Wkrótce po uruchomieniu Vela, a następnie mniej więcej co 6 godzin | Zapewnienie aktualności i bezpieczeństwa Vela (prawnie uzasadniony interes, art. 6 ust. 1 lit. f RODO) |
| Stałe żądanie pobrania aktualnych kursów walut względem USD (jedynym parametrem jest waluta bazowa, USD) wraz z Twoim adresem IP i standardowymi danymi żądania | Frankfurter | Przy wczytaniu launchera (zwykle przy uruchomieniu Vela), chyba że Vela ma kursy z ostatnich 6 godzin, oraz gdy wybierzesz Refresh Currency Rates (Odśwież kursy walut) | Zapewnienie natychmiastowego przeliczania walut (prawnie uzasadniony interes, art. 6 ust. 1 lit. f RODO) |
| Stałe żądanie aktualnych kursów kryptowalut względem USD; kody walut lub kryptowalut oraz daty przy pobieraniu historii kursów | Coinbase, Frankfurter | Gdy sprawdzasz kryptowalutę lub historię kursu | Udzielenie odpowiedzi na Twoje zapytanie (wykonanie umowy, art. 6 ust. 1 lit. b RODO) |
| Szerokość i długość geograficzna miejsca, którego pogodę sprawdzasz, zaokrąglone do ok. 1 km, wraz z Twoim adresem IP i standardowymi danymi żądania | Nasz serwer, który pobiera prognozę od MET Norway, przekazując wyłącznie współrzędne | Gdy sprawdzasz pogodę, najwyżej raz dla danego miejsca do czasu aktualizacji prognozy (co najmniej 30 minut w krajach nordyckich, 3 godziny w pozostałych) | Udzielenie odpowiedzi na Twoje zapytanie (wykonanie umowy, art. 6 ust. 1 lit. b RODO) |
| Stałe żądanie bez parametrów o publiczny adres IP widoczny z internetu, wraz z Twoim adresem IP i standardowymi danymi żądania | Cloudflare (1.1.1.1) | Tylko gdy w launcherze pytasz o swój publiczny adres IP („public ip”), nie częściej niż raz na minutę | Udzielenie odpowiedzi na Twoje zapytanie (wykonanie umowy, art. 6 ust. 1 lit. b RODO) |
| Żądania pobrania obrazów wyświetlanych przez rozszerzenia | Strona internetowa, na której znajduje się dany obraz, oraz usługa favicon Google | Gdy rozszerzenie wyświetla obraz lub ikonę strony internetowej | Wyświetlenie obrazu (prawnie uzasadniony interes, art. 6 ust. 1 lit. f RODO) |
| Wszelkie dane wysyłane przez rozszerzenie lub serwer MCP | Jego własne usługi | Gdy z niego korzystasz | Na zasadach określonych w jego własnych warunkach (zob. niżej) |

Vela nie zbiera raportów o awariach. Jeżeli do nas napiszesz, wykorzystujemy Twój adres e-mail i wiadomość, aby Ci
odpowiedzieć (prawnie uzasadniony interes, art. 6 ust. 1 lit. f RODO), a w przypadku reklamacji, odstąpienia od umowy
lub żądania zwrotu – aby rozpatrzyć je zgodnie z przepisami o ochronie konsumentów (obowiązek prawny, art. 6 ust. 1
lit. c RODO). Przechowujemy je tak długo, jak jest to potrzebne do tego celu oraz do obrony przed roszczeniami. Ujawniamy dane organom władzy publicznej wyłącznie wtedy,
gdy wymagają tego przepisy prawa (obowiązek prawny, art. 6 ust. 1 lit. c RODO).

Podanie żadnych z tych danych nie jest obowiązkowe. Bez identyfikatora urządzenia i tokenu urządzenia Vela AI nie może
działać; pozostałe funkcje Vela działają bez nich.

**Prawo do sprzeciwu.** Jeżeli przetwarzamy dane na podstawie prawnie uzasadnionych interesów, możesz w każdej chwili
wnieść sprzeciw z przyczyn związanych z Twoją szczególną sytuacją (art. 21 RODO).

**Wycofanie zgody.** Możesz w każdej chwili wycofać zgodę na statystyki użytkowania, równie łatwo, jak możesz jej
udzielić, wyłączając je w Settings → Privacy. Wycofanie zgody nie wpływa na zgodność z prawem działań
podjętych na podstawie zgody przed jej wycofaniem (art. 7 ust. 3 RODO).

### Vela AI

Vela AI to usługa AI w Vela. Obsługuje funkcje Quick AI, AI Chat, AI Commands, Translate, narzędzia AI oraz
rozszerzenia, które korzystają z AI, chyba że korzystasz z modelu jednego z Twoich własnych dostawców (Twoje własne
klucze AI, niżej). Gdy korzystasz z Vela AI, Vela wysyła
zapytanie do naszego serwera pod adresem `vela-ai.ferrate.app`, który przekazuje je do Anthropic i strumieniowo
przesyła odpowiedź z powrotem.

**Zapytanie może zawierać:**

- treść, którą wpisujesz, oraz wcześniejsze wiadomości z rozmowy;
- dodane przez Ciebie załączniki, takie jak obrazy, pliki i zrzuty ekranu;
- listę narzędzi, z których AI może korzystać, oraz treści odczytane przez te narzędzia. Po włączeniu narzędzi AI albo
  wybraniu narzędzi za pomocą „@” dla danego zapytania AI może odczytywać dane bez pytania za każdym razem: może
  przeszukiwać historię schowka (gdy funkcja Clipboard History jest włączona), wyszukiwać pliki po nazwie, odczytywać
  pliki tekstowe w Twoim folderze użytkownika i w folderach, w których pozwolisz AI wprowadzać zmiany, wyświetlać
  zawartość tych folderów, przeszukiwać Twoje fragmenty tekstu i szybkie odnośniki, pobierać listę tytułów otwartych
  okien, wykonywać obliczenia oraz sprawdzać datę i godzinę. Narzędzia, które coś zmieniają, np. edytują plik w
  dozwolonym folderze, tworzą notatkę, kopiują, otwierają aplikację lub odnośnik, przed wykonaniem czynności proszą
  Cię o potwierdzenie, chyba że wybrano dla nich opcję Always Allow (Zawsze zezwalaj); tak samo narzędzia serwerów
  MCP, chyba że serwer oznacza je jako tylko do odczytu. Same zmiany są wprowadzane na Twoim komputerze; to, co AI
  zapisuje w pliku, jest częścią jego odpowiedzi;
- dane zwracane przez skonfigurowane przez Ciebie serwery MCP. Serwery MCP otrzymują to, o co prosi je AI, na zasadach
  określonych w ich własnych warunkach;
- wyszukiwania w internecie i strony internetowe, o które prosi AI. Wyszukiwania te wykonuje i strony te pobiera
  Anthropic, a nie Twój komputer, więc strony internetowe otrzymują żądania od Anthropic, a nie Twój adres IP.

**Zaplanowane zadania.** Jeśli skonfigurujesz zaplanowane zadanie w Settings → AI → Scheduled Tasks
(Ustawienia → AI → Zaplanowane zadania), Vela wysyła jego pytanie jako zapytanie do Vela AI w wybranych przez Ciebie godzinach,
gdy Vela działa, bez pytania Cię za każdym razem. Narzędzia takiego zadania wyłącznie odczytują dane, jak opisano
powyżej, a z internetu korzystają tylko wtedy, gdy włączysz to dla danego zadania. Odpowiedzi pozostają na Twoim
komputerze, w AI Chat.

Przesyłaj wyłącznie treści, których przetwarzanie przez Anthropic Ci odpowiada. Zapytanie zawiera dane osobowe
dotyczące Ciebie lub innych osób tylko wtedy, gdy podasz je w zapytaniu lub znajdują się one w udostępnianych przez
Ciebie treściach.

**Co robi z nim nasz serwer.** Sprawdza zapytanie, oblicza jego koszt w kredytach i przekazuje je dalej. Nie
przechowuje ani nie zapisuje w logach promptów, załączników ani odpowiedzi. Jego logi zawierają krótkie wpisy o
zdarzeniach, np. jeden na każde zakończone zapytanie, z kodem wyniku, modelem, liczbą tokenów, naliczonymi kredytami,
informacją, czy model odmówił wykonania zapytania, oraz fragmentem skrótu identyfikatora urządzenia. Nie zawierają
żadnych treści ani adresów IP.

Przy każdym zapytaniu nasz serwer przekazuje Anthropic pseudonimowy identyfikator tego komputera: skrót z kluczem
(keyed hash) identyfikatora urządzenia, utworzony przy użyciu tajnego klucza, którym dysponuje wyłącznie nasz serwer.
Pozwala to Anthropic zgłaszać nadużycia z danego komputera bez ujawniania Twojej tożsamości, a nam – zablokować ten
komputer.

**Gdy model odmawia.** Claude może odmówić wykonania zapytania naruszającego Usage Policy (zasady korzystania) firmy
Anthropic; Vela wyświetla wtedy komunikat „Vela AI can't help with that.” („Vela AI nie może w tym pomóc”). Nasz
serwer zapisuje dla danego komputera znacznik czasu każdego odrzuconego zapytania, nigdy samo zapytanie. Trzy
odrzucone zapytania w ciągu 24 godzin powodują wstrzymanie Vela AI na tym komputerze na 24 godziny, a my możemy
otrzymać e-mail z fragmentem skrótu identyfikatora tego komputera i informacją, kiedy wstrzymanie się kończy.

**Co robi z nim Anthropic.** Anthropic przetwarza zapytania na nasze zlecenie na podstawie swoich [Commercial
Terms](https://www.anthropic.com/legal/commercial-terms) (warunków handlowych) i [Data Processing
Addendum](https://www.anthropic.com/legal/data-processing-addendum) (umowy powierzenia przetwarzania danych). Zgodnie
z tymi warunkami, w brzmieniu opublikowanym w chwili sporządzania niniejszej polityki:

- Anthropic nie może trenować swoich modeli na treściach przesyłanych przez Ciebie za pośrednictwem Vela AI ani na
  odpowiedziach;
- w ramach standardowego okresu przechowywania Anthropic usuwa dane wejściowe i wyjściowe API w ciągu 30 dni;
- jeżeli zautomatyzowane systemy bezpieczeństwa Anthropic oznaczą zapytanie jako naruszające [Usage
  Policy](https://www.anthropic.com/legal/aup), Anthropic może przechowywać to zapytanie i odpowiedź na nie do 2 lat,
  a oceny bezpieczeństwa (safety scores) – do 7 lat;
- Anthropic może przechowywać dane dłużej, jeżeli wymagają tego przepisy prawa.

Anthropic odpowiada za własne przetwarzanie na podstawie tych warunków oraz swojego [Privacy
Center](https://privacy.claude.com) (centrum prywatności). Nie mamy nad nim kontroli.

### Twoje własne klucze AI (Vela Pro)

W Vela Pro (oraz w okresie beta) możesz zamiast Vela AI korzystać z własnego klucza API od Anthropic lub usługi
zgodnej z OpenAI (np. OpenAI, OpenRouter lub LM Studio) albo z modeli lokalnych przez Ollama.

- **Twoje klucze pozostają na Twoim komputerze.** Vela przechowuje je zaszyfrowane za pomocą Windows Data Protection
  dla Twojego konta użytkownika, wraz z wpisanymi przez Ciebie adresami serwerów. Nigdy nie są do nas wysyłane. Klucz
  do usługi zgodnej z OpenAI jest wysyłany wyłącznie do serwera, dla którego go wpisano.
- **Zapytania trafiają bezpośrednio do Twojego dostawcy.** Gdy korzystasz z jego modelu, Vela wysyła zapytanie,
  zawierające te same rodzaje treści co zapytanie do Vela AI (to, co wpisujesz, wcześniejsze wiadomości rozmowy,
  załączniki oraz to, co zwracają narzędzia AI i serwery MCP), wraz z Twoim kluczem, bezpośrednio z Twojego komputera
  do wybranego przez Ciebie dostawcy (w przypadku Ollama pod ustawiony przez Ciebie adres, zwykle na tym komputerze).
  Vela łączy się z nim także wtedy, gdy zapisujesz lub sprawdzasz klucz, oraz aby pobrać listę jego modeli. Nic z tego
  nie przechodzi przez nasz serwer i nie otrzymujemy z tych zapytań niczego: ani ich treści, ani Twojego klucza. Nie
  zużywają one kredytów Vela AI. (Jeżeli włączysz anonimowe statystyki użytkowania, ich dzienne liczniki zapytań AI
  obejmują także te zapytania, bez dostawcy, modelu ani jakiejkolwiek treści.)
- **Twój dostawca przetwarza je na podstawie Twojej umowy z nim.** Dostawca przetwarza te zapytania jako Twój własny
  dostawca, w zależności od jego warunków jako Twój podmiot przetwarzający albo jako odrębny administrator, na
  podstawie swoich warunków i polityki prywatności, a nie naszych. Nie jesteśmy stroną tej umowy i nie mamy wpływu na
  to, jak, gdzie ani jak długo przetwarza on Twoje dane. Zapoznaj się z jego warunkami przed rozpoczęciem korzystania,
  zwłaszcza w przypadku danych osobowych.

Bez Vela Pro zapisane klucze pozostają na Twoim komputerze, zaszyfrowane i nieużywane, a Vela korzysta z Vela AI.
Klucz możesz w każdej chwili usunąć w Settings → AI.

### Screen Awareness

Funkcja Screen Awareness (**Ask About the Focused Window**) pozwala zapytać Vela AI o aplikację, w której pracujesz.
Jest częścią Vela Pro, a w okresie beta można ją bezpłatnie wypróbować.

**Co odczytuje i kiedy.** Tylko gdy z niej skorzystasz (z launchera lub za pomocą jej skrótu klawiszowego), Vela
odczytuje na Twoim komputerze okno, które masz na pierwszym planie: zrzut ekranu tego okna, zaznaczony w nim tekst
oraz nazwę aplikacji i tytuł okna. Dołączane jest tylko to jedno okno, a nie cały ekran. Vela pokazuje te dane w AI
Chat jako załączniki, a każdy z nich możesz usunąć.

**Kiedy dane opuszczają Twój komputer.** Gdy Vela odczytuje okno, nic nie jest wysyłane. Dopiero gdy wyślesz
wiadomość, pozostawione załączniki trafiają wraz z nią do Vela AI, jak opisano powyżej: przez nasz serwer, który ich
nie przechowuje, do Anthropic. Jeżeli czat korzysta z Twojego własnego klucza (Vela Pro), trafiają bezpośrednio do tego
dostawcy, jak opisano w części „Twoje własne klucze AI”. Jeżeli ich nie wyślesz, nigdy nie opuszczą Twojego komputera. Jeżeli je wyślesz, zostaną
zapisane wraz z czatem na Twoim komputerze, tak jak inne załączniki.

**Twój wybór.** Przed pierwszym użyciem Vela informuje, co i dokąd wysyła, i niczego nie odczytuje, dopóki na to nie
pozwolisz. Funkcję Screen Awareness możesz w każdej chwili wyłączyć w Settings → AI → Use Screen Awareness.

**Czego nigdy nie odczytuje.** Własnych okien Vela, menedżerów haseł, okien logowania systemu Windows, okien
przeglądania prywatnego oraz okien, które proszą system Windows, aby ich nie przechwytywać.

Zrzut ekranu może zawierać informacje o innych osobach, np. nazwiska w wiadomości e-mail. Wysyłaj go tylko wtedy, gdy
możesz je udostępnić.

### Twój identyfikator urządzenia i kredyty

Nie ma logowania. Vela AI przyznaje kredyty każdemu komputerowi, dlatego Vela tworzy dla tego komputera pseudonimowy
identyfikator urządzenia. Jest on wyprowadzany z identyfikatora komputera w systemie Windows (MachineGuid) za pomocą
funkcji jednokierunkowej właściwej dla Vela, dlatego nie można go przekształcić z powrotem w identyfikator komputera
ani powiązać z identyfikatorami, które wyprowadzają z niego inne aplikacje. Jeżeli identyfikatora komputera nie można
odczytać, Vela używa identyfikatora zapisanego wcześniej lub identyfikatora losowego.

Gdy ten komputer po raz pierwszy korzysta z Vela AI lub wyświetla swoje saldo, Vela wysyła do naszego serwera
identyfikator urządzenia, wersję aplikacji i numer kompilacji systemu Windows, a serwer odpowiada tokenem urządzenia.
Vela przechowuje token na tym komputerze w postaci zaszyfrowanej (lub wyłącznie w pamięci, jeżeli szyfrowanie systemu
Windows nie jest dostępne) i wysyła go wraz z wersją aplikacji przy każdym zapytaniu do Vela AI i przy każdym
wyświetleniu salda. Nasz serwer nie przechowuje wersji aplikacji ani numeru kompilacji systemu Windows.

Dla każdego urządzenia nasz serwer przechowuje:

- identyfikator urządzenia oraz informację, czy urządzenie jest zarejestrowane lub zablokowane;
- kredyty wykorzystane w każdym tygodniu oraz kredyty zarezerwowane przez zapytania, które są jeszcze w toku;
- przez około dobę – identyfikatory zakończonych zapytań, aby żadne zapytanie nie zostało rozliczone dwukrotnie;
- informację, kiedy komputer ostatnio korzystał z Vela AI, w tym kiedy ostatnio wyświetlał saldo;
- znaczniki czasu odrzuconych zapytań oraz ewentualne wstrzymanie;
- dwie postacie skrótu identyfikatora urządzenia (tę zapisywaną w naszych logach i tę, którą otrzymuje Anthropic) w
  indeksie, który pozwala nam na ich podstawie odnaleźć rekord urządzenia, np. aby zablokować komputer zgłoszony przez
  Anthropic. Indeks nie zawiera identyfikatorów urządzeń.

Na podstawie tych rekordów nasz serwer tworzy też dwa rodzaje liczników bez żadnego identyfikatora: ile urządzeń
zarejestrowało się każdego dnia oraz ile urządzeń wykorzystało w danym tygodniu jakiekolwiek kredyty i przekroczyło 10%,
25%, 50%, 75%, 90% i 100% swoich tygodniowych kredytów. Każdy licznik zawiera wyłącznie dzień lub tydzień, próg oraz
obowiązującą wówczas tygodniową liczbę kredytów, nigdy identyfikator urządzenia, skrót ani kwotę wydaną przez
urządzenie, więc nie można go powiązać z komputerem. Wykorzystujemy je do ustalania uczciwych limitów kredytów (prawnie
uzasadniony interes, art. 6 ust. 1 lit. f). Liczniki te powstają niezależnie od tego, czy statystyki użytkowania są
włączone, ponieważ korzystają wyłącznie z danych, które nasz serwer już ma, i są przechowywane przez trzy miesiące.

**Delete My Vela AI Data** (Usuń moje dane Vela AI; Settings → Beta lub Settings → AI) natychmiast usuwa rekord tego
komputera z naszego serwera, w tym liczniki użycia tego komputera, znaczniki czasu odrzuconych zapytań oraz wpisy w
indeksie. Pozostają dwie informacje, aby usuwania danych nie można było wykorzystać do obchodzenia limitów: liczba
kredytów wykorzystanych w bieżącym tygodniu, jako pojedyncza liczba, do końca tygodnia; oraz ewentualna blokada lub
ewentualne wstrzymanie (wstrzymanie – do jego zakończenia). Nie ma to wpływu na Twoje czaty na tym komputerze. Gdy
następnym razem skorzystasz z Vela AI, komputer zarejestruje się ponownie, co jest liczone jako nowe urządzenie w
ramach limitów Twojej sieci. Usunięte dane mogą pozostawać w historii magazynu Cloudflare umożliwiającej odzyskiwanie
danych przez maksymalnie 30 dni.

### Vela Pro: zakup i licencje

Ta część obowiązuje, gdy Vela Pro będzie w sprzedaży.

**Zakup.** Vela Pro sprzedaje **Paddle** (Paddle.com Market Limited), które jest sprzedawcą (merchant of record):
przyjmuje płatność, nalicza podatek od sprzedaży i wysyła potwierdzenia. Przy zakupie podajesz Paddle swoje imię i
nazwisko, adres e-mail, kraj, dane płatności oraz, w razie potrzeby, numer identyfikacji podatkowej, zgodnie z
[polityką prywatności Paddle](https://www.paddle.com/legal/privacy). Paddle jest niezależnym administratorem tych danych.
Nigdy nie widzimy Twoich danych płatności ani adresu pocztowego.

**Od Paddle otrzymujemy** identyfikatory Twojej subskrypcji, konta klienta i transakcji, status i daty subskrypcji
(odnowienie, zakończenie lub wstrzymanie, nieudana płatność) oraz zwroty i obciążenia zwrotne (chargebacki).
Wykorzystujemy je do wydania i zakończenia Twojej licencji (umowa, art. 6 ust. 1 lit. b RODO).

**Twój klucz licencyjny.** Nasz serwer licencji tworzy losowy klucz licencyjny i pokazuje go jednorazowo na stronie
potwierdzenia zakupu. Wysyła go też do Ciebie e-mailem: w tym celu jednorazowo odczytuje Twój adres e-mail z Paddle i
wysyła wiadomość przez usługę poczty Cloudflare. Następnie przechowuje wyłącznie skrót adresu z kluczem (HMAC z
tajnym kluczem), aby funkcja **Resend Key** mogła wysłać nowy klucz na podany przez Ciebie adres, jeżeli się zgadza.
Nasz serwer nigdy nie przechowuje samego klucza, tylko jego skrót z kluczem (klucza z zakupu i ostatnich kluczy
wysłanych przez Resend Key, najwyżej 5); do czasu wysłania klucza e-mailem (i
przez godzinę później, aby strona potwierdzenia mogła go pokazać ponownie) jest on przechowywany w postaci
zaszyfrowanej, najwyżej przez 7 dni.

**Aktywacja komputera.** Gdy aktywujesz klucz, Vela wysyła do naszego serwera licencji klucz, pseudonimowy
identyfikator urządzenia tego komputera (zob. „Twój identyfikator urządzenia i kredyty”), wersję aplikacji i
kompilację Windows. Serwer przechowuje dla licencji: identyfikatory urządzeń maksymalnie 3 komputerów wraz z datą
aktywacji i ostatniego sprawdzenia każdego z nich, a przez 30 dni – komputery dodane do licencji (aby ograniczyć, jak
często klucz przechodzi między komputerami). Serwer licencji nie przechowuje wersji aplikacji ani kompilacji Windows.
Odsyła podpisany token licencji, który Vela przechowuje w postaci zaszyfrowanej na tym komputerze i odnawia mniej
więcej raz dziennie. W Vela Pro żądania Vela AI zawierają ten token, aby nasz serwer mógł zastosować kredyty Pro, które
należą do licencji i są liczone łącznie dla wszystkich jej komputerów.

**Ochrona przed nadużyciami.** Nieudane aktywacje są liczone dla sieci pod skrótem adresu IP z kluczem przez 2 dni, a
Cloudflare ogranicza liczbę żądań wysyłanych z jednej sieci (prawnie uzasadniony interes, art. 6 ust. 1 lit. f RODO).

**Usunięcie komputera.** Dezaktywacja komputera w Settings → Account natychmiast usuwa jego identyfikator urządzenia z
licencji.

**Powiadomienia o Twojej subskrypcji.** Gdy musimy poinformować Cię o zmianie Vela Pro, jej ceny lub warunków albo o
Twojej licencji (np. przed jej zakończeniem), odczytujemy w tym momencie Twój adres e-mail z Paddle i wysyłamy Ci
wiadomość przez Cloudflare Email Service, tak jak klucz (umowa, art. 6 ust. 1 lit. b RODO; obowiązek prawny, art. 6 ust. 1 lit. c RODO, gdy powiadomienia wymagają
przepisy). Nie przechowujemy adresu w tym celu. Nie wysyłamy e-maili marketingowych.

### Nasza strona internetowa

**Odwiedziny.** Naszą stronę internetową vela.ferrate.app hostuje Cloudflare, który w naszym imieniu przetwarza Twój
adres IP i standardowe dane żądania (np. otwieraną stronę, przeglądarkę i czas), aby dostarczać stronę i ją chronić
(prawnie uzasadniony interes, art. 6 ust. 1 lit. f RODO). Wyłączyliśmy logi strony, więc nie przechowujemy niczego o
Twojej wizycie. Strona nie używa plików cookie ani narzędzi analitycznych i nie wczytuje niczego z innych witryn, z
wyjątkiem kasy Paddle, gdy zdecydujesz się na zakup.

**Pobieranie.** Przyciski Download (Pobierz) prowadzą do instalatora w serwisie GitHub, który przy pobieraniu
otrzymuje Twój adres IP i standardowe dane żądania, na zasadach określonych w GitHub Privacy Statement (zob.
„Aktualizacje”).

**Zakup.** Strona z cenami (Pricing) wczytuje skrypt kasy Paddle (Paddle.js) z serwerów Paddle dopiero po kliknięciu
Subscribe (Subskrybuj) albo po otwarciu linku do płatności od Paddle. Od tej chwili Paddle otrzymuje Twój adres IP,
standardowe dane żądania i dane wpisane w kasie jako niezależny administrator, zgodnie z
[polityką prywatności Paddle](https://www.paddle.com/legal/privacy), a jego kasa może zapisywać dane w Twojej
przeglądarce, np. w celu zapobiegania oszustwom. Sam zakup opisuje część „Vela Pro: zakup i licencje”.

**Wyświetlenie nowego klucza.** Przed otwarciem kasy strona tworzy losowy kod odbioru i przechowuje go w tej karcie
przeglądarki (w jej pamięci sesji, czyszczonej po zamknięciu karty). Kasa otrzymuje wyłącznie jednokierunkowy skrót
tego kodu, który nasz serwer licencji przechowuje razem z Twoim nowym kluczem. Po zapłacie strona przechowuje w karcie
również identyfikator transakcji Paddle i wysyła oba do naszego serwera licencji, vela-license.ferrate.app, który
pokazuje klucz, gdy kod się zgadza (umowa, art. 6 ust. 1 lit. b RODO). Strona nigdy nie zapisuje klucza.

**Resend Key (Wyślij klucz ponownie).** Wpisany adres jest wysyłany do naszego serwera licencji. Serwer porównuje
skrót tego adresu z kluczem ze skrótami zapisanymi dla licencji i, jeżeli pasuje on do aktywnej licencji, wysyła na
niego e-mailem nowy klucz (umowa, art. 6 ust. 1 lit. b RODO). Aby ograniczyć, jak często można prosić o klucz dla
jednego adresu, serwer liczy żądania dla każdego adresu w ciągu dnia pod tym skrótem z kluczem i usuwa te liczniki w
ciągu 2 dni (prawnie uzasadniony interes, art. 6 ust. 1 lit. f RODO). Strona odpowiada tak samo bez względu na to, czy
adres pasował.

### Twój adres IP

Każde połączenie ujawnia Twój adres IP. Nasz serwer wykorzystuje go wyłącznie w celu zapobiegania nadużyciom, np. aby
ograniczyć liczbę nowych urządzeń, które może zarejestrować jedna sieć, oraz liczbę bezpłatnych kredytów, które jedna
sieć może wykorzystać w tygodniu.

Nasz serwer nigdy nie przechowuje Twojego adresu IP. Przechowuje wyłącznie jego skrót z kluczem (HMAC z tajnym
kluczem). Adresy IPv6 są grupowane według pierwszej połowy (/64), a wszyscy korzystający z tego samego adresu lub tej
samej podsieci /64 są traktowani jako jedna sieć. Pod tym skrótem serwer przechowuje przez 30 dni znaczniki czasu
rejestracji nowych urządzeń, a ponadto licznik zapytań na minutę oraz liczbę kredytów wykorzystanych przez sieć w
danym tygodniu. Usuwa je wszystkie po ich wygaśnięciu, w ciągu około miesiąca od ostatniego skorzystania z Vela AI w
danej sieci.

Cloudflare, który hostuje nasz serwer, przetwarza dane połączeń, w tym Twój adres IP, w celu dostarczania i ochrony
usługi. Wyłączyliśmy logi żądań Cloudflare dla naszego serwera.

### Anonimowe statystyki użytkowania

Statystyki użytkowania są **wyłączone, dopóki ich nie włączysz**: na ekranie Welcome, w Settings → Privacy lub gdy
Vela zapyta o nie jeden raz w launcherze po kilku dniach korzystania, jeżeli nie odpowiedziano na ekranie Welcome
(zignorowanie tego pytania pozostawia je wyłączone). Gdy są włączone, Vela raz dziennie wysyła krótki raport, który pokazuje nam, z jakich funkcji korzystają
użytkownicy, czy nadal korzystają z Vela i co nie działa. Raport zawiera:

- wersję aplikacji i kanał aktualizacji;
- numer kompilacji systemu Windows, architekturę procesora i język wyświetlania;
- styl interfejsu i motyw;
- przybliżony czas od pierwszego uruchomienia Vela na tym komputerze, w przedziałach (np. „od 7 do 13 dni”);
- w dniu, w którym korzystasz z Vela: informację, czy był to pierwszy dzień korzystania na tym komputerze w danym
  tygodniu i w danym miesiącu, oraz w ilu z ostatnich 7 dni Vela była używana;
- liczbę użyć każdej wbudowanej funkcji w danym dniu;
- liczbę użyć poleceń rozszerzeń, jako jedną łączną liczbę dla wszystkich;
- liczbę zainstalowanych rozszerzeń (bez wskazania, których);
- liczbę otwarć launchera; rodzaj wybranego wyniku, np. aplikacja, polecenie lub wynik kalkulatora (nigdy który);
  sposób uruchomienia (z launchera, aliasem, skrótem klawiszowym lub odnośnikiem); oraz liczbę zamknięć launchera bez
  wybrania czegokolwiek, według tego, co pokazywał (nic nie wpisano, odpowiedź, wyniki lub brak wyników);
- liczbę zapytań do AI wysłanych z każdej części aplikacji;
- liczbę wystąpień każdego kodu błędu.

Raport nie zawiera identyfikatora instalacji, identyfikatora urządzenia ani żadnych treści: wyszukiwań, zawartości
schowka, plików ani promptów, ani nazw aplikacji, plików czy czegokolwiek innego, co wybierasz. Aby rozpoznać pierwszy
dzień korzystania i policzyć dni, Vela przechowuje na tym komputerze tydzień i miesiąc ostatniego dnia korzystania oraz
dni korzystania z ostatniego tygodnia; są one usuwane razem z licznikami, gdy wyłączysz statystyki użytkowania. Nasz
punkt końcowy (endpoint) nie odczytuje Twojego adresu IP, nie tworzy jego skrótu, nie przechowuje go ani nie zapisuje w
logach. Każdy raport jest przechowywany jako oddzielne wiersze, bez identyfikatora raportu: jeden z danymi o aplikacji i
komputerze oraz po jednym dla każdego licznika lub informacji o dniu, zawierający wyłącznie tę informację, dzień, wersję
aplikacji i kanał aktualizacji, więc wierszy nie można z powrotem połączyć w raport jednego komputera. Są one
przechowywane przez trzy miesiące. Raporty za dni, w których Vela nie mogła ich wysłać, są wysyłane później.

Zliczanie na Twoim komputerze i wysyłanie z niego raportów wymagają Twojej zgody, której udzielasz, włączając
statystyki użytkowania (art. 5 ust. 3 dyrektywy 2002/58/WE; w Polsce art. 399 Prawa komunikacji elektronicznej). Same
raporty są anonimowe, więc po ich otrzymaniu nie stanowią danych osobowych.

Możesz w każdej chwili wyłączyć statystyki użytkowania w **Settings → Privacy**. Vela nie wysyła wtedy już
niczego i usuwa niewysłane liczniki. Gdy statystyki są wyłączone, Vela niczego nie zlicza. Opcja **Show What's Sent**
(Pokaż, co jest wysyłane), dostępna w tym samym miejscu, pokazuje ostatni raport dokładnie w takiej postaci, w jakiej
został wysłany. Ponieważ raporty nie zawierają identyfikatora, nie możemy powiązać raportu z Tobą ani usunąć raportów
konkretnej osoby.

### Aktualizacje

Vela sprawdza w serwisie GitHub dostępność nowej wersji wkrótce po uruchomieniu, a następnie mniej więcej co 6 godzin
w trakcie działania, i pobiera ją, jeżeli włączona jest opcja Download Updates Automatically (Automatycznie pobieraj
aktualizacje; Settings → About) lub gdy zdecydujesz się na aktualizację. GitHub, Inc. otrzymuje Twój adres IP i
standardowe dane żądania, na zasadach określonych w [GitHub Privacy
Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

### Kursy walut i kryptowalut

Aby przeliczanie walut działało natychmiast, Vela pobiera aktualne kursy walut z api.frankfurter.dev (Frankfurter)
przy wczytaniu launchera (zwykle przy uruchomieniu Vela), chyba że ma już kursy z ostatnich 6 godzin, a także gdy
wybierzesz Refresh Currency Rates (Odśwież kursy walut). Vela wysyła stałe żądanie aktualnych kursów względem USD, bez
innych parametrów; Frankfurter otrzymuje Twój adres IP i standardowe dane żądania.

Gdy sprawdzasz kryptowalutę lub historię kursu, Vela wysyła z Twojego komputera zapytania bezpośrednio do
następujących dostawców (aktualne kursy kryptowalut – stałym żądaniem względem USD, historię kursów – z kodami walut
lub kryptowalut oraz datami):

- kursy kryptowalut z api.coinbase.com i historię cen z api.exchange.coinbase.com (Coinbase);
- historię kursów walut z api.frankfurter.dev (Frankfurter, na podstawie kursów Europejskiego Banku Centralnego).

Zapytania te nie zawierają żadnych innych Twoich danych. Każdy dostawca otrzymuje Twój adres IP i standardowe dane
żądania, na zasadach określonych we własnej polityce prywatności. My nie otrzymujemy żadnych z tych danych.

### Pogoda

Gdy sprawdzasz pogodę w launcherze („weather”, „paris weather”, „pogoda w Krakowie”), Vela pobiera prognozę z naszego
serwera. Zapytanie jest wysyłane, gdy przestaniesz pisać, i zawiera wyłącznie szerokość i długość geograficzną
miejsca, zaokrąglone do dwóch miejsc po przecinku (ok. 1 km). Nasz serwer pobiera prognozę z api.met.no, prowadzonego
przez Norweski Instytut Meteorologiczny (MET Norway), norweski organ publiczny, i przekazuje MET Norway wyłącznie te
zaokrąglone współrzędne oraz nazwę Vela, której warunki MET Norway wymagają od każdej aplikacji. MET Norway nigdy nie
otrzymuje w tych zapytaniach Twojego adresu IP ani żadnych innych informacji o Tobie. (Działania karty **Open Forecast
in Browser** i **Data from MET Norway** otwierają w przeglądarce strony Yr i MET Norway, jak każdy inny link.)

Nasz serwer przechowuje każdą prognozę w pamięci podręcznej Cloudflare, wyłącznie pod jej zaokrąglonymi
współrzędnymi, przez maksymalnie dobę, dzięki czemu wszyscy pytający o to samo miejsce otrzymują tę samą kopię do czasu
aktualizacji prognozy wskazanego przez MET Norway (co najmniej 30 minut w krajach nordyckich i 3 godziny w
pozostałych, zgodnie z warunkami MET Norway). Serwer nie zapisuje tych zapytań w logach ani nie
przechowuje Twojego adresu IP. Aby jedna sieć nie mogła przeciążyć usługi, zlicza zapytania o pogodę z danej sieci
przez minutę pod tym samym skrótem adresu IP z kluczem, którego używa Vela AI (zob. „Twój adres IP”), w mechanizmie
ograniczania liczby zapytań Cloudflare. Cloudflare, który hostuje nasz serwer, widzi Twój adres IP i zaokrąglone
współrzędne podczas dostarczania zapytania. Ostatnie prognozy są też przechowywane na Twoim komputerze, aby można było
pokazać ostatnią z nich bez dostępu do internetu lub gdy nasz serwer jest niedostępny.

Miejsca są wyszukiwane na liście dołączonej do Vela, a godziny wschodu i zachodu słońca są obliczane na Twoim
komputerze: żadna z tych czynności niczego nie wysyła. Gdy wyszukiwanie nie wskazuje miejsca, Vela używa miasta
odpowiadającego strefie czasowej Windows albo miejsca wybranego w Settings → Weather (Ustawienia → Pogoda). Vela
nigdy nie ustala Twojego położenia na podstawie adresu IP ani usług lokalizacji Windows.

### Twój publiczny adres IP

Odpowiedzi o tym komputerze w launcherze (bateria, miejsce na dyskach, czas pracy, Wi-Fi, lokalny adres IP, pamięć,
procesor, wersja Windows, ekrany) oraz odpowiedzi o datach są obliczane na Twoim komputerze i nigdzie nie są wysyłane.
Jedynym wyjątkiem jest Twój publiczny adres IP: komputer go nie zna, więc gdy o niego zapytasz (na przykład wpisując
„public ip”), Vela wysyła jedno stałe żądanie, bez parametrów, plików cookie ani identyfikatorów, na adres
https://1.1.1.1/cdn-cgi/trace (a gdy nie ma połączenia IPv4 – na adres IPv6 tej samej usługi Cloudflare). Cloudflare,
Inc. otrzymuje Twój adres IP i standardowe dane żądania i odpowiada adresem, który widzi, oraz kodem kraju; Vela je
wyświetla i przechowuje w pamięci przez minutę, nie zapisuje ich. Cloudflare przetwarza to żądanie jako odrębny
administrator na zasadach określonych w [Cloudflare Privacy Policy](https://www.cloudflare.com/privacypolicy/). My nie
otrzymujemy żadnych z tych danych.

### Obrazy wyświetlane przez rozszerzenia

Rozszerzenia z uprawnieniem dostępu do sieci mogą wyświetlać obrazy z dowolnego adresu https. Każdy obraz jest
pobierany przez Vela bezpośrednio ze strony internetowej, na której się znajduje, na żądanie wysłane z Twojego
komputera, więc strona ta otrzymuje Twój adres IP i standardowe dane żądania. Gdy rozszerzenie wyświetla ikonę strony
internetowej, Vela może pobrać ją z usługi favicon Google, która otrzymuje nazwę domeny tej strony (np.
`example.com`), Twój adres IP i standardowe dane żądania, na zasadach określonych w [Polityce prywatności
Google](https://policies.google.com/privacy).

### Rozszerzenia, serwery MCP i odnośniki

Rozszerzenia i serwery MCP są tworzone przez inne podmioty, a nie przez nas. Rozszerzenie z uprawnieniem dostępu do
sieci lub dodany przez Ciebie serwer MCP mogą wysyłać dane do własnych usług, na zasadach określonych w ich własnych
warunkach i politykach prywatności, nad którymi nie mamy kontroli. Zapoznaj się z nimi przed instalacją. Gdy
rozszerzenie korzysta z AI, takie zapytanie przechodzi przez Vela AI w sposób opisany powyżej.

Odnośniki otwierane z Vela otwierają się w Twojej przeglądarce, a odwiedzane strony internetowe przetwarzają Twoje
dane na zasadach określonych we własnych politykach.

## Odbiorcy danych

Nie sprzedajemy Twoich danych ani nie udostępniamy ich w celach reklamowych. Następujący dostawcy przetwarzają dane w
naszym imieniu jako podmioty przetwarzające, na podstawie umów powierzenia przetwarzania danych:

| Dostawca | Cel | Lokalizacja |
|---|---|---|
| Cloudflare, Inc. | Hosting naszego serwera, jego magazynu danych i statystyk użytkowania oraz naszej strony internetowej vela.ferrate.app; gdy Vela Pro będzie w sprzedaży, także naszego serwera licencji i wiadomości e-mail z kluczem licencyjnym | Sieć globalna; spółka w USA |
| Anthropic (Anthropic Ireland, Limited oraz Anthropic, PBC) | Obsługa modeli Claude, wyszukiwania w internecie i pobierania stron internetowych dla Vela AI | USA i inne państwa |

Następujące podmioty otrzymują dane bezpośrednio z Twojego komputera i przetwarzają je jako odrębni administratorzy na
podstawie własnych polityk prywatności: Paddle (gdy Vela Pro będzie w sprzedaży: zakup, jako sprzedawca,
oraz jego kasa na naszej stronie internetowej), GitHub (aktualizacje oraz instalator, do którego prowadzi
nasza strona internetowa), Frankfurter i Coinbase (kursy), Cloudflare
(sprawdzanie publicznego adresu IP),
Google i strony internetowe, z których rozszerzenia wyświetlają obrazy, oraz usługi instalowanych przez Ciebie
rozszerzeń i serwerów MCP. W Vela Pro dostawca AI, z którego korzystasz za pomocą własnego klucza, otrzymuje Twoje
zapytania bezpośrednio z Twojego komputera i przetwarza je na podstawie Twojej umowy z nim, a nie w naszym imieniu.

Możemy również ujawniać dane, jeżeli wymagają tego przepisy prawa.

## Przekazywanie danych poza EOG

Cloudflare i Anthropic przetwarzają dane w Stanach Zjednoczonych i innych państwach spoza Europejskiego Obszaru
Gospodarczego (EOG). Przekazywanie to jest zabezpieczone:

- **Anthropic:** standardowymi klauzulami umownymi Komisji Europejskiej zawartymi w Data Processing Addendum
  Anthropic;
- **Cloudflare:** ramami ochrony danych UE–USA (EU-U.S. Data Privacy Framework), w ramach których Cloudflare posiada
  certyfikację, oraz standardowymi klauzulami umownymi zawartymi w Data Processing Addendum Cloudflare.

Możesz otrzymać kopię dokumentów określających te zabezpieczenia, pisząc na adres contact@ferrate.app.

## Okres przechowywania danych

| Dane | Okres przechowywania |
|---|---|
| Prompty, załączniki i odpowiedzi (nasz serwer) | Nie są przechowywane; są jedynie przekazywane dalej |
| Prompty, załączniki i odpowiedzi (Anthropic) | Do 30 dni; do 2 lat, jeżeli zostaną oznaczone jako naruszające Usage Policy |
| Rekord urządzenia (identyfikator urządzenia, status, kredyty, ostatnie użycie, skróty identyfikatorów) | Do czasu usunięcia za pomocą Delete My Vela AI Data albo do upływu 12 miesięcy od ostatniego skorzystania z Vela AI lub wyświetlenia salda na tym komputerze. Blokada obowiązuje do czasu jej zniesienia przez nas |
| Liczba kredytów wykorzystanych w bieżącym tygodniu po użyciu Delete My Vela AI Data (jedna liczba) | Do końca tygodnia |
| Liczba kredytów wykorzystanych przez urządzenie w tygodniu | Usuwana przy pierwszym skorzystaniu z Vela AI przez ten komputer po zakończeniu tygodnia lub wraz z rekordem |
| Znaczniki czasu odrzuconych zapytań | Usuwane przy pierwszym skorzystaniu z Vela AI przez ten komputer po upływie 24 godzin lub wraz z rekordem; wstrzymanie trwa 24 godziny |
| Identyfikatory zakończonych zapytań | Około 1 doby |
| Liczniki powiązane ze skrótem adresu IP | Do ich wygaśnięcia, w ciągu około miesiąca od ostatniego skorzystania z usługi w danej sieci |
| Prognozy pogody w pamięci podręcznej (zaokrąglone współrzędne i prognoza, bez informacji o Tobie) | Do 1 doby |
| Logi serwera (bez treści, bez adresów IP) | Do 7 dni, zgodnie z zasadami przechowywania logów Cloudflare |
| Wysyłane do nas e-maile z alertami (kwoty wydatków, kody błędów, skrót identyfikatora wstrzymanego komputera) | Do 90 dni |
| E-maile, które do nas wysyłasz | Tak długo, jak jest to potrzebne do udzielenia odpowiedzi i obrony przed roszczeniami |
| Statystyki użytkowania oraz liczniki rejestracji i tygodniowego wykorzystania kredytów tworzone przez nasz serwer | Trzy miesiące |
| Gdy Vela Pro będzie w sprzedaży: licencja (identyfikatory subskrypcji i klienta w Paddle, status i daty, zwroty i obciążenia zwrotne, skróty z kluczem klucza licencyjnego i adresu e-mail) | Przez czas trwania subskrypcji, a następnie przez 6 lat po jej zakończeniu, dopóki można zgłaszać roszczenia z nią związane (art. 118 Kodeksu cywilnego); potem dane są usuwane |
| Twój adres e-mail na potrzeby powiadomienia o subskrypcji | Nie jest przechowywany; odczytujemy go z Paddle, gdy do Ciebie piszemy |
| Komputer objęty licencją (identyfikator urządzenia, data aktywacji i ostatniego sprawdzenia) | Do jego dezaktywacji albo razem z licencją |
| Nowy klucz licencyjny, zaszyfrowany, wraz z identyfikatorem transakcji i skrótem kodu odbioru ze strony potwierdzenia zakupu | Do wysłania go e-mailem i upływu godziny, najwyżej 7 dni |
| Komputery dodane do licencji; nieudane aktywacje według skrótu sieci; identyfikatory zdarzeń Paddle | 30 dni; 2 dni; 90 dni |
| Tygodniowe wykorzystanie kredytów Vela AI przez licencję Pro (nasz serwer Vela AI, pod skrótem identyfikatora licencji z kluczem, wraz z rezerwacjami trwających żądań) | Do końca tygodnia |
| Żądania Resend Key dla adresu (dzienny licznik pod skrótem adresu z kluczem) | Do 2 dni |
| Odwiedziny naszej strony internetowej (Cloudflare) | Nie są przez nas rejestrowane ani przechowywane |
| Kod odbioru i identyfikator transakcji na stronie potwierdzenia zakupu | W tej karcie przeglądarki, do jej zamknięcia |
| Dane na Twoim komputerze | Do czasu ich usunięcia przez Ciebie |

## Twoje prawa

Na podstawie RODO masz prawo do:

- **dostępu** do danych osobowych, które przechowujemy na Twój temat, i otrzymania ich kopii;
- **sprostowania** danych, jeżeli są nieprawidłowe;
- **usunięcia** danych;
- **ograniczenia** ich przetwarzania;
- **wniesienia sprzeciwu** wobec przetwarzania opartego na naszych prawnie uzasadnionych interesach;
- **przenoszenia danych**, czyli otrzymania dostarczonych nam przez Ciebie danych osobowych w ustrukturyzowanym,
  powszechnie używanym formacie nadającym się do odczytu maszynowego oraz przesłania ich innemu administratorowi, a
  gdy jest to technicznie możliwe – żądania, abyśmy przesłali je bezpośrednio temu administratorowi, jeżeli
  przetwarzamy je w sposób zautomatyzowany na podstawie Twojej zgody lub umowy (art. 20 RODO).

Aby skorzystać z tych praw, napisz na adres **contact@ferrate.app**. Odpowiadamy bez zbędnej zwłoki, a w każdym razie
w terminie miesiąca od otrzymania żądania. W razie potrzeby, z uwagi na skomplikowany charakter żądania lub liczbę
żądań, możemy przedłużyć ten termin o kolejne dwa miesiące; poinformujemy Cię o tym, wraz z przyczynami, w terminie
miesiąca od otrzymania żądania (art. 12 ust. 3 RODO).

**Samodzielne usuwanie danych.** Użyj funkcji **Delete My Vela AI Data** na danym komputerze. Funkcja używa tokenu
urządzenia do potwierdzenia, którego komputera dotyczy żądanie, i natychmiast usuwa jego rekord z naszego serwera
(zob. „Twój identyfikator urządzenia i kredyty”). Dane na Twoim komputerze są usuwane, gdy usuniesz je w Vela lub
usuniesz folder `%APPDATA%\Vela`.

**Identyfikacja.** Nie ma kont użytkowników, więc nie możemy odnaleźć Twoich danych na podstawie imienia i nazwiska
ani adresu e-mail. (Gdy Vela Pro będzie w sprzedaży: licencję możemy odnaleźć na podstawie adresu e-mail
podanego przy zakupie, poprzez jego skrót z kluczem, albo na podstawie klucza licencyjnego.) Nie jesteśmy w stanie zidentyfikować Cię na podstawie liczników powiązanych ze skrótem adresu IP
ani na podstawie rekordu urządzenia, dopóki nie wykażesz, do którego komputera on należy. Jeżeli możemy wykazać, że
nie jesteśmy w stanie zidentyfikować Cię na podstawie takich danych, prawa z art. 15–20 RODO mają zastosowanie, gdy
przekażesz nam dodatkowe informacje umożliwiające Twoją identyfikację w tych danych (art. 11 ust. 2 RODO). W przypadku
rekordu Vela AI tego komputera robi to za Ciebie aplikacja: funkcja Delete My Vela AI Data używa tokenu urządzenia do
uwierzytelnienia żądania usunięcia rekordu tego komputera. W przypadku innych żądań napisz do nas z danego komputera
lub wskaż nam, jak zidentyfikować rekord; możemy poprosić Cię o potwierdzenie żądania z tego komputera. Jeżeli mimo to
nie będziemy w stanie zidentyfikować Twoich danych, w miarę możliwości poinformujemy Cię o tym. Statystyki użytkowania
są anonimowe i nie zawierają identyfikatora, więc nie możemy odnaleźć ani usunąć statystyk konkretnej osoby.

Obsługujemy żądania dotyczące danych, które Anthropic i Cloudflare przetwarzają w naszym imieniu. W sprawie danych
przechowywanych przez GitHub, dostawców kursów, Google i innych niezależnych dostawców skontaktuj się z nimi
bezpośrednio.

**Skargi.** Możesz wnieść skargę do organu nadzorczego, w szczególności w państwie członkowskim UE swojego zwykłego
pobytu, swojego miejsca pracy lub miejsca popełnienia domniemanego naruszenia (art. 77 RODO). W Polsce jest nim Prezes
Urzędu Ochrony Danych Osobowych (Prezes UODO), [uodo.gov.pl](https://uodo.gov.pl).

## Zautomatyzowane podejmowanie decyzji

Nie podejmujemy wobec Ciebie decyzji, które opierają się wyłącznie na zautomatyzowanym przetwarzaniu i wywołują skutki
prawne lub w podobny sposób istotnie na Ciebie wpływają. Automatyczne limity Vela AI, takie jak tygodniowy limit sieci
lub 24-godzinne wstrzymanie po odrzuconych zapytaniach, jedynie czasowo wstrzymują bezpłatne korzystanie z AI. O
zablokowaniu komputera decydujemy my, a nie system automatyczny. Napisz do nas, jeżeli uważasz, że wstrzymanie lub
blokada były niezasadne.

## Dzieci

Vela jest przeznaczona dla osób dorosłych, które ukończyły 18 lat. Nie przetwarzamy świadomie danych osób poniżej 18.
roku życia. Jeżeli uważasz, że z Vela AI korzystała osoba małoletnia, napisz do nas, a usuniemy dane, które będziemy w
stanie usunąć.

## Bezpieczeństwo

Nasz serwer działa w infrastrukturze Cloudflare, a połączenia z nim są szyfrowane (HTTPS). Jego klucze są
przechowywane jako zaszyfrowane sekrety Cloudflare. Tokeny urządzeń są podpisywane przez nasz serwer i przechowywane w
postaci zaszyfrowanej na Twoim komputerze. Żaden system nie jest całkowicie bezpieczny. W razie naruszenia ochrony
danych osobowych zgłosimy je organowi nadzorczemu i zawiadomimy osoby, których ono dotyczy, zgodnie z wymogami RODO.

## Nasza odpowiedzialność

Odpowiadamy za przetwarzanie przez nas Twoich danych w sposób opisany w niniejszej polityce. To, co postanowisz
przesłać do Vela AI, Twoich własnych dostawców AI, rozszerzeń, serwerów MCP lub innych usług, zależy od Twojej
decyzji. Niezależni dostawcy, tacy jak GitHub, dostawcy kursów, Google, dostawcy AI, z których korzystasz za pomocą
własnych kluczy, autorzy rozszerzeń i serwerów MCP oraz strony internetowe, odpowiadają za własne
przetwarzanie, podobnie jak Anthropic odpowiada za przetwarzanie, którego dokonuje na podstawie własnych warunków.

## Zmiany niniejszej polityki

Możemy aktualizować niniejszą politykę, np. gdy w Vela pojawią się nowe funkcje, gdy zakończy się okres beta lub gdy
zmienią się przepisy prawa. Data na początku dokumentu wskazuje aktualną wersję. O istotnych zmianach poinformujemy w
Vela lub w informacjach o wydaniu, zanim wejdą w życie.

## Kontakt

Marcin Wojtyniak, prowadzący działalność pod nazwą Ferrate · Polska · **contact@ferrate.app**

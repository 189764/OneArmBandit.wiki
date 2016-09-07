Welcome to the OneArmBandit wiki!

1. Ogólny opis gry
2. Architektura
3. Pakiety, klasy
4. Wzorce projektowe
5. Funkcjonalność
6. Cechy szczególne
7. Testy

Ad.1.

Gra będzie symulować mini kasyno, w którym możemy zagrać w jednorękiego bandytę. Aby użytkownik mógł uczestniczyć w grze musi posiadać własne konto. Jeśli go nie ma – oczywiście ma możliwość zarejestrować się. Oprócz samej gry, użytkownik ma możliwość śledzić swoje wyniki oraz monitorować ranking porównując się z innymi graczami. 
Sama gra polega na wielokrotnym losowaniu trzech symboli, oczekując takiego samego wyniku. Symbole są wybierane losowo przez program. 
Ponadto można zalogować się na panel admina (domyślnie login i hasło: admin). Wtedy administrator może wybierać nagrodę za poszczególne symbole oraz przelewać pieniądze z banku do bandyty.
Oczywiście każdy użytkownik może się również wylogować i zalogować ponownie lub zarejestrować nowe konto.

Ad.2.

W naszym programie wykorzystaliśmy architekturę typy klient-serwer. Charakteryzuje się ona tym, że współdziałają ze sobą dwie kategorie systemu: klient oraz serwer. Komunikacja miedzy procesami w naszym programie odbywa się przy pomocy socketów. Dla każdego klienta w momencie udanego połączenia tworzony jest nowy wątek, wobec czego jeden klient = jeden wątek. Komunikacja między serwerem, a klientem rozpoczyna się po stronie serwera. Po swojej stronie serwer tworzy gniazdo o określonych parametrach takich jak: port oraz kanał komunikacyjny a następnie czeka na połączenie ze strony klienta. Za ustanowienie połączenia odpowiedzialny jest klient. Aby ustanowić połączenie klient musi znać host serwera oraz numer portu. Kolejnym krokiem jest zatwierdzenie przez serwer połączenia ze strony klienta. Za komunikację między klientem a serwerem odpowiedzialne są strumienie wejściowe i strumienie wyjściowe. Za połączenie pomiędzy klientem a serwerem odpowiedzialne są dwie klasy: ClientConnector oraz ClientSendReceive

ClientConnector -> server socket 
ClientSendReceive    -> client socket

W klasie ClientConnector tworzymy gniazdo serwera a później definiujemy parametry takie jak: adres hosta oraz adres portu.W dalszym kroku oczekujemy na połączenie ze strony klienta na tym gnieździe. Następnie po akceptacji połączenia od klienta tworzone jest gniazdo komunikacyjne zawierające informacje o połączonym kliencie oraz obsłudze jego zadań. Ostatnim krokiem jest komunikacja przy pomocy strumieni powiązanych z odpowiednim gniazdem.

Ad.3.

Przede wszystkim mamy podział na trzy grupy pakietów: client, server oraz shared.
Pierwsza z nich zawiera podpakiety frames oraz networkClient. Pierwszy z nich zawiera szereg klas odpowiedzialnych za wyświetlanie poszczególnych okienek z podziałem na klasy odpowiedzialne za widok oraz logikę:

AdminManagement - klasy odpowiedzialne za wyświetlenie okna, za pomocą którego możemy…
ChangingPassword – w tym oknie mamy możliwość dokonania zmiany hasła.
GameFrame - 
Login – umożliwia logowanie oraz rejestrację użytkownika.
MainUser - 
Ranking – okno umożliwiające odczyt wyników.
Registration - 

Pakiet client.networkClient odpowiada za połączenie z serwerem po stronie klienta. W pakiecie tym znajdziemy cztery klasy. Dwie z nich odpowiedzialne są za odbieranie oraz przesyłanie danych do serwera: PickUpFromServer oraz DeliverToServer.  Główna funkcjonalność tego pakietu mieści się w klasie ServerConnector. Znajdziemy w niej jednocześnie metody odpowiedzialne za zestawienie oraz zerwanie połączenia. 

Za zarządzanie wyżej wymienionymi klasami odpowiada klasa Main w pakiecie client.

Kolejne pakiety są z grupy server. Pierwszy pakiet posiada pięć klas, w tym klasę Main, która sprowadza się do uruchomienia klasy Server. Pozostałe trzy klasy (Bandit, CentralBank oraz UserThread) odpowiedzialne są za obsługę gry. 

W pakiecie server.exceptions znajdują się dwie klasy (NotEnoughMoneyException i NotEnoughMoneyInBanditException) odpowiedzialne za obsługę wyjątkowej sutuacji, kiedy gracz nie posiada środków na kocie, aby dalej prowadzić grę. Wtedy gra zostaje przerwana. 

Ostatni pakiet z grupy server: networkServer, odpowiedzialny jest za komunikację między klientem, a serverem. Klasa ClientConnector jest gniazdem serwera, zaś klasa ClientSendReceive jest gniazdem klienta (o czym wspomniane jest w wcześniej opisanym punkcie „Architektura”).

Ostatnim typem pakietów, jaki stworzyliśmy w folderze src, są pakiety shared. Główna klasa ConnectionConfiguration odpowiedzialna jest za zbudowanie konfiguracji. Kolejny pakiet shared.data zawiera klasę User, która przechowuje ustawienia użytkownika, takie jak jego login, hasło, ilość punktów oraz informację, czy jest administratorem. Niezbędna również była klasa OutOfRangeStakeException obsługująca wyjątek. Znalazła się ona w pakiecie shared.data.userException. Kolejne wyjątki zostały obsłużone w pakiecie shared.exceptions.resourcesLibraryExceptions w klasach BadStructureException oraz LackOfFileException. Dotyczą one pakietu shared.resourcesLibrary, który posiada dwie klasy abstrakcyje: AbstractLocalization oraz AbstractResourcesLibrary. Pierwszą z nich dziedziczy klasa Directory odpowiedzialna za … oraz klasa Resource odpowiedzialna za … .Druga z klas abstrakcyjnych jest dziedziczona przez klasę SerializationLibrary, która obsługuje zapis oraz odczyt danych z pliku za pomocą biblioteki XSTREAM. 
Ostatni pakiet z grupy shared to packet. Posiada on trzy klasy. Klasa Data zawiera w sobie wszystkie pola odpowiedzialne za przechowywanie ustawień użytkownika, takich jak login, hasło, punkty, ranking oraz czy jest adminem. Klasa Instruction jest typu enum i została stworzona w celu … . Zaś klasa Package implementuje bibliotekę Serializable i jest dziedziczona przez klasę Data. Taki zabieg umożliwił … .

W całej strukturze naszego programu umieściliśmy katalog test, w którym znajdziemy wszystkie testy, które pokrywają … % całego kodu.

Ad 4.

Wzorce projektowe zastosowane w projekcie: 
- singleton - używany do zbudowania i przechowywania dokładnie jednego egzemplarza konfiguracji warstwy sieciowej. Został on użyty w klasie "ConnectionConfiguration" w pakiecie "shared".
- wzorzec obserwatora - wykorzystywany jest do nasłuchiwania przez klienta przychodzących pakietów od serwera. Jego implementacja znajduje się w klasach:
 1) IDataListener - interfejs
 2) PickUpFromServer - zawiera listę listenerów
 3) pozostałe klasy implementuja metodę handleData z interfejsu IDataListener i obsługują w ten sposób przychodzący pakiet

Ad 5.

Po uruchomieniu programu w zależności od tego na jakie konto zalogujemy się, wyświetlą się nam dwa panele posiadające inne funkcjonalności
1) Panel administratora:
 Pozwala na ustawienie nagród za poszczególne symbole oraz przelanie pieniędzy z banku centralnego do maszyny bandyty
 Administrator oczywiście może również wylogować się z konta
2) Panel gracza:
 Gracz może rozpocząć grę, sprawdzić stan swojego konta, a także wyświetlić ranking wszystkich graczy w formie tabeli.
 Ponadto może zmienić swoje hasło i oczywiście wylogować się z konta.
 Sam mechanizm gry polega na wybraniu stawki i kliknięciu przycisku "bet". Wtedy serwer przesyła nam wylosowana planszę,   która zostaje wyświetlona w oknie gry, a gracz otrzymuje informację ile pieniędzy wygrał.

Ad 6. 

Dodatkowe, unikalne cechy:
- wielowątkowość - w pakiecie server znajduje się klasa UserThread, która implementuje interfejs Runnable. Każdy nowy klient (nowe podłączenie do serwera) to jeden nowy wątek. Wobec tego jeden klient=jeden wątek.
- biblioteka zasobów - moduł będący opakowaniem biblioteki XStream pozwala w łatwy dla innych programistów sposób serializować i deserializować obiekty. Wystarczy utworzyć obiekt klasy ResourceLibrary a potem można już zapisywać i odczytywać dowolne obiekty (również listy) w prosty sposób mogąc jednocześnie podawać względną ścieżkę zapisu.

Ad 7. Do testowania naszego programu zostały napisane testy jednostkowe z użyciem Mockito.
Również nasze repozytorium na GitHubie zostało zintegrowane z Travisem.

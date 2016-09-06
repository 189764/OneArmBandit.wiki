Welcome to the OneArmBandit wiki!

1. Ogólny opis gry
2. Architektura
3. Pakiety, klasy
4. Wzorce projektowe
5. Funkcjonalność

Ad.1.

	Gra będzie symulować mini kasyno, w którym dokonujemy “zakupu” punktów, a następnie zgromadzone środki wykorzystujemy w naszej grze. Aby użytkownik mógł uczestniczyć w grze musi posiadać własne konto. Jeśli go nie ma – oczywiście ma możliwość się zarejestrować. Oprócz samej gry, użytkownik ma możliwość śledzić swoje wyniki oraz monitorować ranking porównując się z innymi graczami. 
Sama gra polega na wielokrotnemu losowaniu trzech symboli, oczekując takiego samego wyniku. Symbole są wybierane losowo przez program.
Gra kończy się jeśli użytkownik wylosował trzy takie same symbole lub skończyły mu się środki na koncie.

Ad.2.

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
…

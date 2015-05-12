### Przykład implementacji hosta usługi

Projekt: Board.Host
Klasa: Program
Metoda: Main
Oczekiwany kod:
* Mechanizm using:
* Tworzy nowy obiekt „host” typu ServiceHost z typem BoardService jako parametrem przekazanym do konstruktora
* W ramach sekcji kodu należy:
 * Otworzyć połączenie – metoda Open na obiekcie host
 * Na konsoli wypisać przywitanie i monit oczekiwania na enter
 * Wywołać oczekiwanie na klawisz Enter na konsoli (metoda ReadLine)
 * Zamknąć połączenie – metoda Close na obiekcie host

### Przykład konfiguracji usługi

Projekt: Board.Host
Plik: App.config
W elemencie konfiguracji musi znaleźć się element system.serviceModel z zawartością:
* Kolekcją definicji usług w elemencie services
* Definicją przykładowej usługi w elemencie service, o nazwie odpowiadającej typowi implementującemu usługę Board.Service.BoardService
 * Definicją punktu końcowego w elemencie endpoint, z definicją ABC
 * Hosta aplikacji wraz z podstawowym adresem, do celów testowych można użyć adresu komputera lokalnego

Wystarczy usunąć znaczniki okalające komentarza „<!--” „-->”

### Przykład: definicja kontraktu usługi

Projekt: Board.Contract
Interfejs: IBoardService
Interfejs musi mieć atrybut klasy ServiceContract
Operacje interfejsu muszą mieć atrybuty klasy OperationContract


### Przykład: Manualne tworzenie punktu końcowego klienta 

Projekt: Board.Client
Klasa: ServiceFactory
Metoda: GetService
Kod:

1. Utworzenie nowego obiektu klasy NetTcpBinding i utrwalenie w zmiennej tymczasowej
2. Utworzenie nowego obiektu klasy EndpointAddress (_url przkazany jest jako argument do konstruktora) i utrwalenie w zmiennej tymczasowej
3. Utworzenie nowego obiektu klasy ChannelFactory
 * IBoardService jest parametrem typu
 * Konstruktor przyjmuje obiekty tymczasowe zdefiniowane w 1. i 2.
4. Utworzenie obiektu (proxy) właściwej usługi za pomocą metody CreateChannel na obiekcie utworzonym w punkcie 3.
5. Zwrócenie obiektu utworzonego w punkcie 4.

### Przykład: konfiguracja usługi typu „PerCall”

Projekt: Board.Service
Klasa BoardService
Dodanie atrybutu: ServiceBehavior
* Właściwość InstanceContextMode zainicjowana wartością InstanceContextMode.PerCall

Czy pojawił się błąd podczas testowania? 

### Przykład: Singleton dla BoardService

Projekt: Board.Service
Klasa: BoardRepository
Należy dodać statyczne pola :
* Tylko do odczytu typu object, zainicjalizowane nowym obiektem służące do blokowania dostępu do singletona
* Typu IBoardService, niezainicjalizowane, służące do trzymania instancji do singletona

Należy zmienić metodę get dla statycznej właściwości Instance (implementacja podwójnego sprawdzenia):
* Sprawdzić czy instancja singletona jest nullem, w przypadku prawdy:
  * Zablokować dostęp do singletona za pomocą instrukcji lock
    * Sprawdzić czy instancja singletona jest nullem, w przypadku prawdy:
      * Utworzyć nowy obiekt BoardRepository i przypisać go do instancji singletona
* Zwrócić wartość singletona

### Przykład: Ograniczenie dostępu do operacji na kolekcji w BoardService  

Projekt: Board.Service

Klasa: BoardRepository

Należy dodać tylko do odczytu pole typu object, zainicjalizowane nowym obiektem służące do blokowania dostępu do kolekcji

Należy blokować dostęp do w/w obiektu w metodzie AddInfo w momencie dodania elementu do kolekcji

Klasa: BoardService

Konstruktor

W momencie inicjalizacji pola _repository należy użyć statycznej właściwości Instance z klasy BoardRepository







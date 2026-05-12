# Проект по дисциплине "Технологии и методы программирования"
---
Участники: (Группа - 251-351) 
1) Агеев Олег Игоревич
2) Попов Эльдан Русланович
3) Станкевич Михаил Дмитриевич
4) Фролов Алексий Игоревич
---
## Вводные данные к проекту: 
1) DES (Data Encryption Standart)
2) md5 (Message Digest Method 5)
3) Метод секущих
4) Проверка того, что ответ пользователя есть цикл заданного графа
---
## Стурктура GIT:
![alt](https://drive.google.com/file/d/1oVW3lqNfRgYFVV_Ty05X_Bu66CDzaK7b/view?usp=sharing)
**ответственный за git** - Попов Эльдан

### Общая архитектура проекта

Приложение построено по клиент-серверной архитектуре.
Основные части проекта:

- **GUI-клиент** — предоставляет пользователю окна авторизации, регистрации и основного меню.
- **TCP-клиент** — отвечает за подключение к серверу, отправку команд и получение ответов.
- **TCP-сервер** — принимает подключения клиентов и создает отдельный обработчик для каждого клиента.
- **Обработчик клиента** — разбирает команды пользователя и вызывает нужную функциональность.
- **База данных** — хранит данные пользователей для регистрации и авторизации.

### Структура GIT  
  
В проекте используется следующая логика ветвления:  
  
- `main` — основная стабильная ветка проекта, в которую попадают проверенные версии.  
- `dev` — интеграционная ветка, в которой объединяются и проверяются готовые части проекта.  
- `data_base` — ветка для разработки базы данных, регистрации и авторизации пользователей.  
- `completed_client` — ветка для разработки и завершения GUI-клиента.  
- `des_cript` — ветка для реализации DES-шифрования, расшифрования и интеграции алгоритма с клиент-серверной логикой.  
- `md5_hash` — ветка для реализации алгоритма MD5 и обработки команд хеширования.  
- `secant_method` — ветка для реализации метода секущих и обработки соответствующих вычислительных команд.  
- `graph_cycle_check` — ветка для реализации проверки цикла графа и обработки соответствующих команд.  
  
### Логика работы с ветками  
  
1. Основная стабильная версия проекта хранится в ветке `main`.  
2. Ветка `dev` используется для интеграции отдельных модулей и проверки их совместной работы.  
3. Каждая функциональная задача разрабатывается в отдельной ветке: `data_base`, `completed_client`, `des_cript`, `md5_hash`, `secant_method`, `graph_cycle_check`.  
4. После завершения разработки отдельного модуля изменения переносятся в `dev`.  
5. В ветке `dev` выполняется общая проверка клиентской, серверной и алгоритмической частей проекта.  
6. После проверки и стабилизации проекта изменения из `dev` переносятся в `main`.
---
## Диаграмма классов для сервера:
```mermaid
classDiagram
    class QObject
    class QTcpServer
    class QTcpSocket
    class QSqlDatabase

    class MyTcpServer {
        -QTcpServer* m_tcpServer
        -QList_ClientHandler m_clients
        +MyTcpServer(QObject* parent)
        +~MyTcpServer()
        -onNewConnection()
        -onClientDisconnected(ClientHandler* handler)
    }

    class ClientHandler {
        -QTcpSocket* m_socket
        -QByteArray m_buffer
        -bool m_authenticated
        -int m_clientId
        -static int s_nextId
        +ClientHandler(QTcpSocket* socket, QObject* parent)
        +~ClientHandler()
        +disconnected(ClientHandler* handler)
        -onReadyRead()
        -onDisconnected()
        -processCommand(QString cmd)
        -sendResponse(QString msg)
        -helpMenu()
        -handleQuit()
        -handleRegister(QStringList parts)
        -handleLogin(QStringList parts)
        -handleLogout()
        -handleDes(QStringList parts)
        -handleMd5(QStringList parts)
        -handleSecant(QStringList parts)
        -handleGraphCycle(QStringList parts)
    }

    class Database {
        -static Database* p_instance
        -static SingletonDestroyer destroyer
        -QSqlDatabase db
        +static getInstance() Database*
        +addUser(QString login, QString password) bool
        +checkUser(QString login, QString password) bool
        -Database(QObject* parent)
        -~Database()
    }

    class SingletonDestroyer {
        -Database* p_instance
        +~SingletonDestroyer()
        +initialize(Database* p)
    }

    class DES {
        -vector_bitset48 subkeys
        +DES()
        +process(QByteArray data, QByteArray key, bool decrypt) QByteArray
        -generateSubkeys(bitset64 key)
        -leftShift(bitset28 bs, int n) bitset28
        -f(bitset32 R, bitset48 k) bitset32
        -bytesToBitset(QByteArray data) bitset64
        -bitsetToBytes(bitset64 bt) QByteArray
    }

    class MD5 {
        +static hash(QString text) QString
        -static F(uint4 x, uint4 y, uint4 z) uint4
        -static G(uint4 x, uint4 y, uint4 z) uint4
        -static H(uint4 x, uint4 y, uint4 z) uint4
        -static I(uint4 x, uint4 y, uint4 z) uint4
        -static rotateLeft(uint4 x, int n) uint4
    }

    QObject <|-- MyTcpServer
    QObject <|-- ClientHandler
    QObject <|-- Database

    MyTcpServer o-- QTcpServer
    MyTcpServer o-- ClientHandler

    ClientHandler --> QTcpSocket
    ClientHandler --> Database : регистрация/авторизация
    ClientHandler --> DES : DES-команды
    ClientHandler --> MD5 : MD5-команды

    Database o-- QSqlDatabase
    SingletonDestroyer --> Database : удаляет singleton
    Database --> SingletonDestroyer : static destroyer
```

## Диаграмма классов для клиента:
```mermaid
classDiagram
    class QObject
    class QWidget
    class QTcpSocket

    class Client {
        -static Client* p_instance
        -static ClientSingletonDestroyer destroyer
        -QMap_clients m_clients
        -QMap_buffers m_buffers
        -int m_nextClientId
        -Client(QObject* parent)
        +~Client()
        +static getInstance() Client*
        +createConnection(QString host, quint16 port) int
        +sendCommand(int clientId, QString cmd)
        +disconnectClient(int clientId)
        -onReadyRead()
        -onDisconnected()
        -onError(SocketError socketError)
        +responseReceived(int clientId, QString response)
    }

    class ClientSingletonDestroyer {
        -Client* p_instance
        +~ClientSingletonDestroyer()
        +initialize(Client* p)
    }

    class LoginWindow {
        -Ui_LoginWindow* ui
        -int m_clientId
        +LoginWindow(QWidget* parent)
        +~LoginWindow()
        -onLoginClicked()
        -onRegisterClicked()
        -onServerResponse(int clientId, QString response)
    }

    class MainWindow {
        -Ui_MainWindow* ui
        -int m_clientId
        +MainWindow(int clientId, QWidget* parent)
        +~MainWindow()
        +static buildDesCommand(QString text, QString key, bool decrypt) QString
        -onHelpClicked()
        -onLogoutClicked()
        -onQuitClicked()
        -onDesClicked()
        -onMd5Clicked()
        -onSecantClicked()
        -onGraphCycleClicked()
        -onServerResponse(int clientId, QString response)
    }

    QObject <|-- Client
    QWidget <|-- LoginWindow
    QWidget <|-- MainWindow

    Client o-- QTcpSocket
    ClientSingletonDestroyer --> Client : удаляет singleton
    Client --> ClientSingletonDestroyer : static destroyer

    LoginWindow --> Client : подключение, LOGIN, REGISTER
    LoginWindow --> MainWindow : открывает после авторизации

    MainWindow --> Client : отправка команд
    MainWindow --> LoginWindow : возврат после LOGOUT
```
---
## Задачи команды:
1) "структура git описание и картинка созданы ветки" - выполнил Попов Эльдан
2) "сервер: обратывать запросы (parse + заглушки остальных функций)" - выполнил Фролов Алексей
3) "сервер: бд в синглтоне" - выполнил Попов Эльдан
4) "сервер: несколько клиентов" - выполнил Фролов Алексей
5) "сервер: подключение бд + полностью работоспособный сервер (авторизация и регистрация "работают, заглушки вместо функционала написаны)" - выполнил Фролов Алексей
6) "docker" - выполнил Попов Эльдан
7) "Диаграмма классов для сервера и для клиента" - выполнил Станкевич Михаил
8) "UseCase" - выполнит Станкевич Михаил
9) "doxigen" - выполнит Станкевич Михаил
10) "оконный интерфейс" - выполнил Агеев Олег
11) "клиент в синглтоне" - выполнил Агеев Олег
12) "клиент готовый" - выполнил Агеев Олег
13) "стратегия тестирования *.xls тест-план+чек-лист из файла" - выполнит Станкевич Михаил
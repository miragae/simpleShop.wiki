# Projekt: Simple Shop

**Uczestnicy:** Michał Lal

**Temat:** prosta aplikacja webowa używająca bazy Northwind, Java EE, serwera aplikacyjnego Wildfly i Hibernate ORM.

**E-mail:** miragae[at]gmail.com

**Stack technologii:**
* baza: MariaDB
* implementacja: Java Enterprise Edition + Enterprise JavaBeans
* ORM: Hibernate
* serwer aplikacyjny: Wildfly
* interfejs użytkownika: JSF + PrimeFaces
* budowanie aplikacji: Maven

**Prezentacja na temat technologii:**
[link do prezentacji](https://docs.google.com/presentation/d/1q4p6vsP4C8_P630oe3euXuAMnvXSfgYUok4Ufpyp4LE)

**Link do maszyny wirtualnej z projektem:**
[link do maszyny](https://drive.google.com/drive/folders/1FmC16aiIkWxXfL4vzTJDzmmXqXaM8i56)
(po uruchomieniu automatycznie uruchamia serwer i przeglądarkę na stronie aplikacji)

# Dokumentacja

## 1. Instrukcja instalacji
### 1.1 Pobierz serwer Wildfly w wersji 15.0.0 final
* wypakuj serwer
* dodaj użytkownika ```bin/add-user.bat```
* uruchom serwer ```bin/standalone.bat```

### 1.2 Pobierz MariaDB 10.3.11
* zainstaluj i uruchom załączony skrypt ```script.sql```

### 1.3 Pobierz sterownik MariaDB ```mariadb-java-client-2.3.0.jar```
* przejdź pod adres ```localhost:9990```
* wykonaj deployment sterownika

### 1.4 Stwórz datasource w panelu sterowania Wildfly
* przejdź pod adres ```localhost:9990```
* stwórz Non-XA Custom Datasource z nazwą JNDI ```java:/simpleShop/northwind```
* wybierz sterownik MariaDB
* wprowadź parametry połączenia ```jdbc:mysql://localhost:3306/northwind```

### 1.5 Uruchom aplikację przy pomocy Maven
* przejdź do lokalizacji folderu ```src```
* wykonaj polecenie ```mvn wildfly:deploy```

### 1.6 Przejdź pod adres ```localhost:8080/SimpleShop-1.0/```


***

## 2. Funkcjonalności systemu

### 2.1 Przeglądanie kategorii
* na stronie głównej po lewej stronie widnieje menu kategorii produktów

### 2.2 Przeglądanie produktów
* po wyborze kategorii można przeglądać produkty

### 2.3 Sprawdzanie klientów, którzy kupili dany produkt
* po kliknięciu przycisku ```Show``` w kolumnie ```Customers```

### 2.4 Sprawdzanie pracowników, którzy sprzedali dany produkt
* po kliknięciu przycisku ```Show``` w kolumnie ```Employees```

### 2.5 Sprawdzanie dostawców danego produktu
* po kliknięciu przycisku ```Show``` w kolumnie ```Suppliers```

### 2.6 Przeglądanie dostawców
* po kliknięciu przycisku ```Show``` w kolumnie ```Suppliers``` naciśnij przycisk ```Show all``` na dole tabelki ```Suppliers```

### 2.7 Sprawdzanie produktów danego dostawcy
* po kliknięciu przycisku ```Show``` w kolumnie ```Products``` w tabeli ```Suppliers```

### 2.8 Dodawanie produktów do koszyka
* po kliknięciu przycisku ```Add to basket``` w kolumnie ```Buy```

### 2.9 Dodawanie kolejnych produktów do koszyka
* po kolejnym kliknięciu przycisku ```Add to basket```

### 2.10 Przeglądanie koszyka
* po kliknięciu przycisku ```Show basket``` w lewym górnym rogu

### 2.11 Modyfikacja ilości zamówionych produktów
* po kliknięciu przycisku ```-``` lub ```+``` w kolumnie ```Count```

### 2.12 Przejście do finalizacji zamówienia
* po kliknięciu przycisku ```Complete order``` w oknie koszyka

### 2.13 Stworzenie nowego klienta
* po kliknięciu przycisku ```New``` w panelu ```Customer```

### 2.14 Wyszukanie istniejącego klienta
* po wpisaniu zapytania w pole ```Search``` w panelu ```Customers``` (wyszukiwarka sprawdza jednocześnie pola ```companyName```, ```contactName``` oraz ```country```)

### 2.15 Wyszukanie istniejącego pracownika
* po wpisaniu zapytania w pole ```Search``` w panelu ```Employees``` (wyszukiwarka sprawdza jednocześnie pola ```firstName```, ```lastName``` oraz ```country```)

### 2.16 Wypełnienie danych zamówienia
* w panelu ```Order```

### 2.17 Przeglądanie zamawianych produktów
* w tabeli ```Ordered products```

### 2.18 Stworzenie zamówienia z aktualizacją danych/stworzeniem klienta
* po kliknięciu przycisku ```Order products``` poniżej tabeli ```Ordered products```

### 2.19 Przeglądanie historii zamówień
* po kliknięciu przycisku ```Show orders``` w prawym górnym rogu na stronie głównej

### 2.20 Usuwanie zamówień
* po kliknięciu przycisku ```Delete``` w wierszu usuwanego zamówienia

***

## 3. Prezentacja technologii

### Konfiguracja połączenia z bazą

Do połączenia z bazą danych Java używa interfejsu JDBC (Java DataBase Connectivity). Aby połączyć się z konkretną bazą danych potrzebny jest nam sterownik (w naszym przypadku ```mariadb-java-client-2.3.0.jar```). Sterownik ten wgrywamy na serwer, aby potem stworzyć połączenie (```datasource```), które zapewnimy aplikacji umieszczonej na serwerze.

Aby skonfigurować połączenie po stronie aplikacji, musimy przygotować plik ```persistence.xml```. Jego strukturę opisuje standard **Java Persistence API**

```xml
<persistence-unit name="simpleShop" transaction-type="JTA">
    <provider>org.hibernate.jpa.HibernatePersistenceProvider</provider>
    <jta-data-source>java:/simpleShop/northwind</jta-data-source>
    <properties>
        <property name="hibernate.show_sql" value="true"/>
        <property name="hibernate.format_sql" value="true"/>
        <property name="hibernate.hbm2ddl.auto" value="validate"/>
        <property name="hibernate.dialect" value="org.hibernate.dialect.MySQLDialect"/>
    </properties>
</persistence-unit>
```

W tagu `provider` podajemy provider jednej z implementacji specyfikacji JPA. 

W `jta-data-source` podajemy połączenie, jakie utworzymy na serwerze aplikacyjnym.

W `properties` możemy zdefiniować m.in. wyświetlania generowanych przez Hibernate zapytań, sposób walidacji schematu bazy danych oraz odpowiedni dla używanego DBMS dialekt.

### Mapowanie encji

Po skonfigurowaniu połączenia z bazą, możemy przystąpić do mapowania. Jako przykładem posłużę się tabelą **orders**

```SQL
CREATE TABLE IF NOT EXISTS `orders` (
  `OrderID` int(11) NOT NULL auto_increment,
  `CustomerID` varchar(5) default NULL,
  `EmployeeID` int(11) default NULL,
  `OrderDate` date default NULL,
  `RequiredDate` date default NULL,
  `ShippedDate` date default NULL,
  `ShipVia` int(11) default NULL,
  `Freight` float(1,0) default '0',
  `ShipName` varchar(40) default NULL,
  `ShipAddress` varchar(60) default NULL,
  `ShipCity` varchar(15) default NULL,
  `ShipRegion` varchar(15) default NULL,
  `ShipPostalCode` varchar(10) default NULL,
  `ShipCountry` varchar(15) default NULL,
  PRIMARY KEY  (`OrderID`)
) ENGINE=MyISAM  DEFAULT CHARSET=latin1 AUTO_INCREMENT=11078 ;
```

Tworzymy klasę, która będzie odpowiadała tej encji. Adnotacje, które będziemy dodawać pochodzą z pakietu `javax.persistence.*`

```Java
    @Entity
    @Table(name = "orders")
    public class Order implements Serializable {
    ...
```

Dodajemy adnotację `@Entity`, aby wskazać klasy mapowane na encje. Hibernate domyślnie szukałby tabeli **order**, dlatego podajemy mu poprawną nazwę w adnotacji `@Table`. Gdyby utworzona klasa miałaby nazwę `Orders`, adnotacja `@Table` nie byłaby potrzebna.

Następnie dodajemy pola odpowiadające kolumnom w bazie danych. Adnotacje dla pól można podawać zarówno przy deklaracji, jak i przy metodach `get`. Dla skrócenia kodu zamieszczę je przy polach.

```Java
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "OrderID")
    private int id;

    @ManyToOne
    @JoinColumn(name = "CustomerID")
    private Customer customer;

    @ManyToOne
    @JoinColumn(name = "EmployeeID")
    private Employee employee;

    private Date orderDate;
    private Date requiredDate;
    private Date shippedDate;

    @ManyToOne
    @JoinColumn(name = "ShipVia")
    private Shipper shipVia;

    @Column(precision=1, scale=0)
    private Float freight;
    private String shipName;
    ...
```

Dla każdej mapowanej encji musimy przypisać jedno z pól jako **klucz główny**. Służy do tego adnotacja `@Id`. Widzimy, że tabela używa sekwencji ```AUTO_INCREMENT``` do śledzenia ostatnio przypisanego klucza. Przypisujemy więc dla tego pola wartość generowaną na podstawie tejże sekwencji `@GeneratedValue(strategy = GenerationType.IDENTITY)`. Dostępne są też inne strategie generowania kluczy.

Ponownie musimy wskazać poprawną nazwę, tym razem kolumny. Wpisujemy w adnotacji `@Column(name = "OrderID")` aby zapewnić mapowanie pola `id` na kolumnę `OrderID`.

Tabela **orders** przechowuje w kolumnach `CustomerID`, `EmployeeID` oraz `ShipVia` klucze obce dla relacji wiele-do-jeden. Hibernate rozpoznaje tą relację po wskazaniu adnotacją typu relacji (`@ManyToOne`) oraz kolumny klucza obcego (`@JoinColumn(name = "CustomerID")`).

W przypadku kolumny `freight` definiujemy precyzję zapisywanej wartości. `@Column(precision=1, scale=0)`

#### Pola nie mapowane
Jeśli chcemy dodać pole lub getter do klasy encji, które nie powinno być mapowane na kolumnę, wystarczy, że użyjemy adnotacji `@Transient`

```Java
    @Transient
    public String getDisplayName() {
    ...
```

### Zapytania i operacje na bazie danych

Do tworzenia zapytań wykorzystujemy obiektowe podejście, jakie zapewnia nam **Criteria API**. Jest to szczególnie przydatne, gdy strukturę zapytań znamy dopiero w trakcie działania programu.

Za pierwszy przykład weźmiemy proste wyszukiwanie po `id`.
```Java    
    @PersistenceContext
    private EntityManager em;

    public T find(int id) {
        CriteriaBuilder cb = em.getCriteriaBuilder();
        CriteriaQuery<T> query = cb.createQuery(getEntityClass());
        Root<T> from = query.from(getEntityClass());
        query.select(from);
        query.where(cb.equal(from.get("id"), id));
        return em.createQuery(query).getSingleResult();
    }
```

Do klasy wstrzykujemy `EntityManager` - instancję zarządzającą klasami encji i warstwą persystencji w Hibernate. Następnie tworzymy `CriteriaBuilder`, który pozwoli nam tworzyć dowolne zapytania.

Przy pomocy buildera tworzymy obiekt zapytania, podając jako parametr klasę encji.

Tworząc `Root<T> from` definiujemy tabelę, z której "zaczynamy" zapytanie. Wybieramy ją jako tabelę odpytywaną `query.select(from);`

W metodzie `CriteriaQuery::where` podajemy warunek. `CriteriaBuilder::equal` zapewnia równość wartości kolumny `from.get("id")` z podanym parametrem `id`.

Następnie tworzymy zapytanie w EntityManagerze `em.createQuery(query)` i otrzymujemy wynik `.getSingleResult();`.

### Łączenie tabel

Jako trudniejszy przykład weźmy wyciągnięcie wszystkich pracowników, którzy zakupili dany produkt.

```Java
    public List<Employee> getAllEmployeesForProduct(Product product) {
        CriteriaBuilder cb = getEntityManager().getCriteriaBuilder();
        CriteriaQuery<Employee> query = cb.createQuery(Employee.class);
        Root<OrderDetails> from = query.from(OrderDetails.class);
        Join<OrderDetails, Order> orderJoin = from.join(OrderDetails_.order);
        Join<Order, Employee> employeeJoin = orderJoin.join(Order_.employee);
        query.where(cb.equal(from.get(OrderDetails_.product), product));
        query.distinct(true);
        query.orderBy(cb.asc(employeeJoin.get(Employee_.id)));
        query.select(employeeJoin);
        return getEntityManager().createQuery(query).getResultList();
    }
```

Zaczynamy od tabeli **order_details**. 
```Java
        Root<OrderDetails> from = query.from(OrderDetails.class);
```

Tworzymy po kolei joiny między **order_details**, a **orders**
```Java
        Join<OrderDetails, Order> orderJoin = from.join(OrderDetails_.order);
```
następnie między **orders**, a **employees**
```Java
        Join<Order, Employee> employeeJoin = orderJoin.join(Order_.employee);
```
Teraz możemy podać jako warunek zgodność pola `product` w `OrderDetails` z podanym produktem,
```Java
        query.where(cb.equal(from.get(OrderDetails_.product), product));
```
uzupełnić zapytanie o wyodrębnianie `query.distinct` i sortowanie `query.orderBy` i otrzymać wyniki.
```Java
        return getEntityManager().createQuery(query).getResultList();
```

Warto zwrócić uwagę, że zamiast podawać nazwę pola jako String, możemy odwołać się do wygenerowanych przez Hibernate klas, zawierających definicje kolumn. Poniżej przykład takiej klasy:
```Java
@Generated(value = "org.hibernate.jpamodelgen.JPAMetaModelEntityProcessor")
@StaticMetamodel(OrderDetails.class)
public abstract class OrderDetails_ {
	public static volatile SingularAttribute<OrderDetails, Integer> id;
	public static volatile SingularAttribute<OrderDetails, Order> order;
	public static volatile SingularAttribute<OrderDetails, Product> product;
	public static volatile SingularAttribute<OrderDetails, Float> unitPrice;
	public static volatile SingularAttribute<OrderDetails, Short> quantity;
	public static volatile SingularAttribute<OrderDetails, Float> discount;
}
```

### Zapis do bazy

Jako, że `EntityManager` sam zarządza transakcjami, do tworzenia i aktualizacji encji wystarczy wywołanie odpowiednich jego metod.

#### Zapis nowego obiektu
```Java
    public void save(T item) {
        em.persist(item);
    }
```
Logi serwera pokażą następujące zapytanie
```
     insert
     into
         orders
         (CustomerID, EmployeeID, freight, orderDate, requiredDate, shipAddress, shipCity, shipCountry, shipName, shipPostalCode, shipRegion, ShipVia, shippedDate)
     values
         (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
```

#### Aktualizacja pobranego obiektu z bazy
```Java
    public void update(T item) {
        em.merge(item);
    }
```
pokaże
```
     update
         customers
     set
         address=?,
         city=?,
         companyName=?,
         contactName=?,
         contactTitle=?,
         country=?,
         fax=?,
         phone=?,
         postalCode=?,
         region=?
     where
         CustomerID=?
```

#### Usunięcie pobranego obiektu z bazy
```Java
    public void remove(T item) {
        em.remove(item);
    }
```
odpowiednio
```
    delete
    from
        orders
    where
        OrderID=?
```

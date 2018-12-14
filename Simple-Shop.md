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

# Dokumentacja

## 1. Instrukcja instalacji
1.1 Pobierz serwer Wildfly w wersji 15.0.0 final
* wypakuj serwer
* dodaj użytkownika ```bin/add-user.bat```
* uruchom serwer ```bin/standalone.bat```

1.2 Pobierz MariaDB 10.3.11
* zainstaluj i uruchom załączony skrypt ```script.sql```

1.3 Pobierz sterownik MariaDB ```mariadb-java-client-2.3.0.jar```
* przejdź pod adres ```localhost:9990```
* wykonaj deployment sterownika

1.4 Stwórz datasource w panelu sterowania Wildfly
* przejdź pod adres ```localhost:9990```
* stwórz Non-XA Custom Datasource z nazwą JNDI ```java:/simpleShop/northwind```
* wybierz sterownik MariaDB
* wprowadź parametry połączenia ```jdbc:mysql://localhost:3306/northwind```

1.5 Uruchom aplikację przy pomocy Maven
* przejdź do lokalizacji folderu ```src```
* wykonaj polecenie ```mvn wildfly:deploy```

1.6 Przejdź pod adres ```localhost:8080/SimpleShop-1.0/```
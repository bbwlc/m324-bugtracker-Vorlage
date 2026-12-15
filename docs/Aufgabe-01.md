# Aufgabe 01 - Ist-Analyse

## Vorgehen

- `java -version` und `./mvnw -v` geprüft (Java 21, Maven 3.9.5)
- In jedem Modul `./mvnw -f <Modul>/pom.xml clean package` ausgeführt
- `./mvnw dependency:tree` für jedes Modul in `docs/tree-<Modul>.txt` gespeichert

## Tabelle

| Modul               | artifactId        | packaging | parent                     | Spring-Boot-Version | Port | spring.application.name     |
| ------------------- | ----------------- | --------- | -------------------------- | ------------------- | ---- | --------------------------- |
| Parent              | bugtracker        | pom       | spring-boot-starter-parent | 3.1.5               | -    | -                           |
| eureka-server       | eureka-server     | jar       | spring-boot-starter-parent | 3.3.3               | 8761 | -                           |
| UserManagement3     | UserManagement3   | jar       | spring-boot-starter-parent | 3.3.3               | 0    | user-management-service     |
| TicketManagement3   | TicketManagement3 | jar       | spring-boot-starter-parent | 3.3.3               | 0    | ticket-management-service   |
| ApplicationCatalog3 | bugtracker        | jar       | spring-boot-starter-parent | 3.3.3               | 0    | application-catalog-service |

## JARs in target/

- eureka-server-0.0.1-SNAPSHOT.jar, 56.7 MB
- UserManagement3-0.0.1-SNAPSHOT.jar, 78.2 MB
- TicketManagement3-0.0.1-SNAPSHOT.jar, 79.7 MB
- bugtracker-0.0.1-SNAPSHOT.jar (ApplicationCatalog3), 77.6 MB

## Unstimmigkeiten

1. eureka-server steht nicht in den Modulen des Parents.
2. Kein Modul erbt vom Parent. ApplicationCatalog3 hat sogar die gleiche artifactId (bugtracker) wie der Parent.
3. Der Parent hat Spring Boot 3.1.5, die Module haben 3.3.3.
4. spring-boot-starter-actuator steht im Parent doppelt.
5. Versionen sind fest eingetragen: h2 2.3.232, data-jpa und data-rest 3.3.3, eureka-client 4.1.3, spring-cloud-commons 4.1.4.

## Gleiche Abhängigkeiten

6 direkte Abhängigkeiten sind in allen drei Microservices gleich: actuator, data-jpa, data-rest, eureka-client, h2 und starter-test. Das sind Kandidaten für eine gemeinsame Konfiguration.

## Screenshots

- java -version und ./mvnw -v

![1797341979217](image/Aufgabe-01/1797341979217.png)

- BUILD SUCCESS eines Moduls

![1797341655865](image/Aufgabe-01/1797341655865.png)

- sizes der verschiedenen jar files:
- ![1797341965386](image/Aufgabe-01/1797341965386.png)
- Auschnitt einer Tree Datei:
- ![1797341461088](image/Aufgabe-01/1797341461088.png)

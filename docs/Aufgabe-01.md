# Aufgabe 01 - Ist-Analyse

Wir haben das Projekt im Originalzustand angeschaut. Wir haben noch nichts geändert.

Wir verwenden Java 21 (Temurin) und Maven 3.9.5. Die Aufgabe will Java 17, aber mit 21 läuft der Build auch.

## Module

- Parent: ch.clip:bugtracker, pom, Boot 3.1.5
- eureka-server: ch.clip:eureka-server, jar, Boot 3.3.3, Port 8761
- UserManagement3: ch.bbw:UserManagement3, jar, Boot 3.3.3, Port 0, Name user-management-service
- TicketManagement3: ch.bbw:TicketManagement3, jar, Boot 3.3.3, Port 0, Name ticket-management-service
- ApplicationCatalog3: ch.bbw:bugtracker, jar, Boot 3.3.3, Port 0, Name application-catalog-service

Alle Module haben spring-boot-starter-parent als Parent. Port 0 heisst, dass Spring einen zufälligen Port wählt.

## Build

Wir haben jedes Modul einzeln gebaut mit `./mvnw -f <Modul>/pom.xml clean package`. Alle vier Builds und Tests waren grün.

JARs in target/:
- eureka-server-0.0.1-SNAPSHOT.jar, 56.7 MB
- UserManagement3-0.0.1-SNAPSHOT.jar, 78.2 MB
- TicketManagement3-0.0.1-SNAPSHOT.jar, 79.7 MB
- bugtracker-0.0.1-SNAPSHOT.jar (ApplicationCatalog3), 77.6 MB

Die JARs sind gross, weil es Fat-JARs sind. Sie enthalten alle Abhängigkeiten.

Der Build im Parent baut nur drei Module. eureka-server fehlt.

## Abhängigkeiten

Die Bäume liegen in docs/tree-<Modul>.txt (erzeugt mit `./mvnw dependency:tree`).

In allen drei Services sind diese 6 direkten Abhängigkeiten gleich:
- spring-boot-starter-actuator
- spring-boot-starter-data-jpa
- spring-boot-starter-data-rest
- spring-cloud-starter-netflix-eureka-client
- h2 (runtime)
- spring-boot-starter-test (test)

Das sind Kandidaten für eine gemeinsame Konfiguration. eureka-server braucht sie aber nicht. Darum gehören sie nicht einfach in den Parent.

## Unstimmigkeiten

1. eureka-server steht nicht in den Modulen des Parents.
2. Kein Modul erbt vom Parent. Alle haben spring-boot-starter-parent als Parent.
3. Der Parent hat Boot 3.1.5, die Module haben 3.3.3.
4. spring-boot-starter-actuator steht im Parent doppelt.
5. ApplicationCatalog3 hat die artifactId bugtracker. So heisst auch der Parent.
6. Die groupId ist gemischt: ch.clip und ch.bbw.
7. Versionen sind fest eingetragen: h2 2.3.232 in drei Modulen, data-jpa und data-rest 3.3.3 in ApplicationCatalog3, eureka-client 4.1.3 und spring-cloud-commons 4.1.4 in UserManagement3.
8. spring-cloud.version und java.version stehen in mehreren Modulen einzeln.
9. Der Parent hat viele Abhängigkeiten (JPA, H2, Web usw.). eureka-server würde sie mitbekommen, obwohl er sie nicht braucht.

## Erweiterung: effektive POM

Mit `./mvnw -f UserManagement3/pom.xml help:effective-pom` sieht man die fertige POM. Die eigene pom.xml hat 85 Zeilen, die effektive über 8500.

Geerbt wird vom spring-boot-starter-parent: Properties (zum Beispiel java.version), Versionen für sehr viele Bibliotheken (dependencyManagement) und Plugin-Einstellungen. Das spring-boot-maven-plugin ist schon so eingestellt, dass es ein Fat-JAR baut.

Die Datei haben wir nicht abgelegt, weil sie lokale Pfade enthält.

## Screenshots

- Terminal: java -version und ./mvnw -v
- Terminal: BUILD SUCCESS von einem Modul
- Terminal: ls -l */target/*.jar
- Terminal: ./mvnw validate im Parent (eureka-server fehlt)
- Ausschnitt aus einer tree-Datei

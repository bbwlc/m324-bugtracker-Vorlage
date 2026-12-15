# Aufgabe 01 – Ist-Analyse

Ich habe das Projekt im Originalzustand untersucht. Ich habe noch nichts geändert.

## Umgebung

```
$ java -version
openjdk version "21.0.11" 2026-04-21 LTS (Temurin)

$ ./mvnw -v
Apache Maven 3.9.5
```

Die Aufgabe verlangt Java 17. Wir verwenden Java 21. Damit läuft der Build auch.

## Module

| Modul               | artifactId                   | packaging | Parent                     | Spring Boot | Port          | spring.application.name     |
| ------------------- | ---------------------------- | --------- | -------------------------- | ----------- | ------------- | --------------------------- |
| Parent              | `ch.clip:bugtracker`       | pom       | spring-boot-starter-parent | 3.1.5       | –            | –                          |
| eureka-server       | `ch.clip:eureka-server`    | jar       | spring-boot-starter-parent | 3.3.3       | 8761          | –                          |
| UserManagement3     | `ch.bbw:UserManagement3`   | jar       | spring-boot-starter-parent | 3.3.3       | 0 (zufällig) | user-management-service     |
| TicketManagement3   | `ch.bbw:TicketManagement3` | jar       | spring-boot-starter-parent | 3.3.3       | 0 (zufällig) | ticket-management-service   |
| ApplicationCatalog3 | `ch.bbw:bugtracker`        | jar       | spring-boot-starter-parent | 3.3.3       | 0 (zufällig) | application-catalog-service |

Rollen:

- **Parent:** Er soll die Module zusammenfassen. Er hat selbst keinen Code.
- **eureka-server:** Das ist die Service-Registry. Die anderen Services melden sich hier an.
- **UserManagement3, TicketManagement3, ApplicationCatalog3:** Das sind die Microservices. Sie bieten REST-Schnittstellen an.

## Build der Module

Jedes Modul habe ich einzeln gebaut:

```
./mvnw -f <Modul>/pom.xml clean package
```

Alle vier Builds waren erfolgreich. Jedes Modul hat einen Test. Alle Tests sind grün.

| Modul               | JAR in `target/`                       | Grösse |
| ------------------- | ---------------------------------------- | ------- |
| eureka-server       | `eureka-server-0.0.1-SNAPSHOT.jar`     | 56.7 MB |
| UserManagement3     | `UserManagement3-0.0.1-SNAPSHOT.jar`   | 78.2 MB |
| TicketManagement3   | `TicketManagement3-0.0.1-SNAPSHOT.jar` | 79.7 MB |
| ApplicationCatalog3 | `bugtracker-0.0.1-SNAPSHOT.jar`        | 77.6 MB |

Die JARs sind so gross, weil es Fat-JARs sind. Sie enthalten alle Abhängigkeiten.
Das JAR von ApplicationCatalog3 heisst `bugtracker`. Das ist verwirrend, denn so heisst auch der Parent.

Der Build im Parent zeigt nur drei Module. eureka-server fehlt:

```
$ ./mvnw validate
Reactor Summary for bugwracker 0.0.1-SNAPSHOT:
TicketManagement3 ...... SUCCESS
UserManagement3 ........ SUCCESS
ApplicationCatalog3 .... SUCCESS
bugwracker ............. SUCCESS
```

## Abhängigkeiten

Die Bäume habe ich so erzeugt:

```
./mvnw -f <Modul>/pom.xml dependency:tree -DoutputFile=../docs/tree-<Modul>.txt
```

Dateien: [tree-eureka-server.txt](tree-eureka-server.txt), [tree-UserManagement3.txt](tree-UserManagement3.txt), [tree-TicketManagement3.txt](tree-TicketManagement3.txt), [tree-ApplicationCatalog3.txt](tree-ApplicationCatalog3.txt).

**6 direkte Abhängigkeiten sind in allen drei Microservices gleich:**

| Abhängigkeit                              | Scope   |
| ------------------------------------------ | ------- |
| spring-boot-starter-actuator               | compile |
| spring-boot-starter-data-jpa               | compile |
| spring-boot-starter-data-rest              | compile |
| spring-cloud-starter-netflix-eureka-client | compile |
| h2                                         | runtime |
| spring-boot-starter-test                   | test    |

Zählt man auch die indirekten Abhängigkeiten, sind es 153 gleiche Artefakte.
Diese Abhängigkeiten sind Kandidaten für eine gemeinsame Konfiguration.
eureka-server braucht aber keine davon (ausser den Tests). Darum gehören sie nicht einfach in den Parent.

## Unstimmigkeiten

1. **eureka-server fehlt im Parent.** Er steht nicht in `<modules>`. Der Parent-Build baut ihn nie.
2. **Kein Modul erbt vom Parent.** Alle Module haben `spring-boot-starter-parent` als Parent. Der Parent `ch.clip:bugtracker` hat darum keine Wirkung.
3. **Verschiedene Spring-Boot-Versionen.** Der Parent hat 3.1.5. Die Module haben 3.3.3.
4. **Actuator ist doppelt.** `spring-boot-starter-actuator` steht im Parent zweimal in `<dependencies>`.
5. **ApplicationCatalog3 hat einen falschen Namen.** Die artifactId ist `bugtracker`. So heisst auch der Parent.
6. **Die groupIds sind verschieden.** Parent und eureka-server haben `ch.clip`. Die drei Services haben `ch.bbw`.
7. **Versionen sind hart codiert:**
   - h2 `2.3.232` in UserManagement3, TicketManagement3 und ApplicationCatalog3.
   - data-jpa und data-rest `3.3.3` in ApplicationCatalog3.
   - eureka-client `4.1.3` (mit Leerzeichen: `<version> 4.1.3</version>`) in UserManagement3.
   - spring-cloud-commons `4.1.4` in UserManagement3. Der Eureka-Client bringt aber 4.1.3 mit. Es sind also zwei verschiedene Versionen im Spiel.
8. **Gleiche Einstellungen stehen mehrfach.** `java.version` steht in jedem Modul. `spring-cloud.version` steht in drei Modulen. UserManagement3 hat gar keine Spring-Cloud-BOM.
9. **Der Parent hat zu viele Abhängigkeiten.** JPA, H2, Data-REST, Web und HATEOAS stehen in `<dependencies>`. Würde eureka-server vom Parent erben, bekäme er diese auch. Er braucht sie aber nicht.
10. **Unnötige Teile.** Der Parent hat ein Asciidoctor-Plugin. Kein Modul nutzt es. eureka-server hat in `application.properties` eine H2-Datenbank konfiguriert, obwohl er keine Datenbank braucht.
11. **Tippfehler.** Der Parent heisst `bugwracker` statt `bugtracker`.

## Erweiterung: effektive POM

```
./mvnw -f UserManagement3/pom.xml help:effective-pom
```

Die eigene `pom.xml` von UserManagement3 hat 85 Zeilen. Die effektive POM hat über 8500 Zeilen.
Der grosse Rest kommt vom Parent `spring-boot-starter-parent` (und dessen Parent `spring-boot-dependencies`).

Geerbt werden zum Beispiel:

- **Properties:** `java.version=17`, `maven.compiler.release=17`, `project.build.sourceEncoding=UTF-8` und Hunderte Versionsnummern.
- **dependencyManagement:** Versionen für über 1500 Bibliotheken. Darum braucht man bei den meisten Abhängigkeiten keine `<version>`.
- **pluginManagement:** Versionen und Einstellungen für viele Plugins, zum Beispiel compiler, surefire und jar.
- **spring-boot-maven-plugin:** Das Goal `repackage` ist schon eingestellt. Es macht aus dem JAR ein Fat-JAR.

Die Datei habe ich nicht abgelegt. Sie enthält lokale Pfade von meinem Rechner.

## Beobachtung

Der Test in ApplicationCatalog3 nutzt Testcontainers. Die Konfiguration ist aber leer. Der Test startet keinen Container und braucht kein Docker.

## Screenshots

![Build eines Moduls](img/a01-build.png)
![JARs in target](img/a01-jars.png)
![dependency:tree](img/a01-tree.png)

Benötigt:

- Terminal mit `java -version` und `./mvnw -v`
- Terminal mit `BUILD SUCCESS` eines Moduls
- Terminal mit `ls -l */target/*.jar`
- Terminal mit `./mvnw validate` im Parent (eureka-server fehlt)
- Ausschnitt aus einer `tree-*.txt`

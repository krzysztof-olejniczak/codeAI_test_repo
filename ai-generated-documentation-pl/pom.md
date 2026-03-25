![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Dokumentacja `pom.xml` i Kod Pseudopliku

![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Zrób to realnie.

---

## `pom.xml` Documentation and Pseudocode

**1. Podsumowanie**

Ten plik `pom.xml` definiuje konfigurację kompilacji dla projektu Java przy użyciu narzędzia build Maven. Określa metadane projektu, zależności oraz wtyczki wymagane do kompilacji, testowania i pakowania projektu.

**2. Narzędzie Build**

Maven

**3. Nazwa Skryptu/Pliku**

`pom.xml`

**4. Dokładna Dokumentacja**

- **Metadane Projektu**

   - **Opis:** Definiuje podstawowe informacje o projekcie, w tym jego ID grupy, ID artefaktu oraz wersję.
   - **Parametry:**
     - `groupId`: Unikatowy identyfikator grupy projektu (np. `org.example`).
     - `artifactId`: Unikatowy identyfikator projektu w jego grupie (np. `dummy-java-project`).
     - `version`: Aktualna wersja projektu (np. `1.0-SNAPSHOT`).
   - **Ważny Logika:**
     - Te wartości służą do identyfikacji i lokalizacji projektu w repozytoriach Maven.

- **Właściwości**

   - **Opis:** Definiuje właściwości projektu obowiązujące w całym procesie build.
   - **Parametry:**
     - `maven.compiler.source`: Określa wersję kodu źródłowego Java (np. `17`).
     - `maven.compiler.target`: Określa wersję bajtów kodu Java (np. `17`).
     - `project.build.sourceEncoding`: Określa kodowanie kodu źródłowego (np. `UTF-8`).
     - `junit.jupiter.version`: Określa wersję JUnit Jupiter używaną do testowania (np. `5.10.0`).
   - **Ważny Logika:**
     - Te właściwości kontrolują różne aspekty build, takie jak kompilacja i frameworki testowe.

- **Zależności**

   - **Opis:** Wylicza zewnętrzne biblioteki i moduły wymagane przez projekt.
   - **Parametry:**
     - `groupId`: Unikatowy identyfikator grupy zależności.
     - `artifactId`: Unikatowy identyfikator zależności w jej grupie.
     - `version`: Specyficzna wersja zależności do użycia.
     - `scope`: Określa użycie zależności (np. `test` dla zależności testowych).
   - **Ważny Logika:**
     - Zależności są rozwiązywane i włączane do ścieżki klas projektu podczas procesu build.

- **Wtyczki**

   - **Opis:** Definiuje wtyczki, które rozszerzają funkcjonalność Maven.
   - **Parametry:**
     - `groupId`: Unikatowy identyfikator grupy wtyczki.
     - `artifactId`: Unikatowy identyfikator wtyczki w jej grupie.
     - `version`: Specyficzna wersja wtyczki do użycia.
   - **Ważny Logika:**
     - Wtyczki wykonują określone zadania podczas procesu build, takie jak uruchamianie testów lub pakowanie projektu.

- **Wtyczka Maven Surefire**

   - **Opis:** Wykonuje testy zdefiniowane w projekcie.
   - **Parametry:**
     - `groupId`: `org.apache.maven.plugins`
     - `artifactId`: `maven-surefire-plugin`
     - `version`: `3.0.0`
   - **Ważny Logika:**
     - Ta wtyczka identyfikuje i uruchamia klasy testowe na podstawie konwencji i konfiguracji.

**5. Wersja Języka**

Java 17

**6. Wersje Zależności**

- `mockito-core`: 5.6.0
- `assertj-core`: 3.24.2
- `junit-jupiter-engine`: 5.10.0
- `junit-jupiter-api`: 5.10.0
- `mockito-junit-jupiter`: 5.6.0
- `maven-surefire-plugin`: 3.0.0

**7. Kod Pseudopliku**

1. **Odczytaj plik `pom.xml`:**
   - Wyodrębnij metadane projektu (groupId, artifactId, wersja).
   - Wyodrębnij właściwości (source, target, encoding, wersja JUnit).
   - Wyodrębnij zależności (groupId, artifactId, wersja, scope).
   - Wyodrębnij wtyczki (groupId, artifactId, wersja).

2. **Ustaw środowisko build:**
   - Konfiguruj kompilator Java na podstawie właściwości `maven.compiler.source` i `maven.compiler.target`.
   - Ustaw kodowanie źródłowe na `project.build.sourceEncoding`.

3. **Rozwiąż zależności:**
   - Pobierz i zainstaluj zależności na podstawie ich `groupId`, `artifactId` i `version`.
   - Dodaj zależności do ścieżki klas projektu.

4. **Wykonaj wtyczkę Maven Surefire:**
   - Zidentyfikuj klasy testowe na podstawie konwencji i konfiguracji.
   - Uruchom testy przy użyciu frameworka testowego JUnit Jupiter.
   - Zgłoś wyniki testów.

5. **Pakuj projekt:**
   - Stwórz archiwum rozsyłane (np. JAR) na podstawie konfiguracji projektu.

6. **Wyjście:**
   - Wygeneruj archiwum pakowanego projektu.
   - Zgłoś wyniki testów.

**8. Ekwiwalenty Zależności i Wtyczek**

- **Wtyczka Maven Surefire:**
    - Gradle: zadanie `test`
    - npm: Jest, Mocha, Jasmine
    - Ant: zadanie `ant test`




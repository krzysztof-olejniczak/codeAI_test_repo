![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---

### Capgemini Logo
![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Uczyń to rzeczywistym

---

## Dokumentacja ogólna dla pakietu example
Pakiet `example` składa się z dwóch głównych klas, `Client` i `Service`, które współpracują ze sobą w celu generowania spersonalizowanych powitań na podstawie długości wprowadzonego imienia. Klasa `Client` oddziałuje z obiektem `Service`, aby określić, czy długość imienia jest parzysta czy nieparzysta, i odpowiednio formatuje powitanie - wielkimi literami, jeśli długość imienia jest parzysta, lub bez zmian, jeśli jest nieparzysta.
### Plik: Client.md
Podany kod Java definiuje klasę `Client`, która współdziała z obiektem `Service` w celu generowania spersonalizowanych powitań. Klasa `Client` zapewnia, że wprowadzone imię nie jest null ani puste i deleguje sprawdzenie parzystości długości imienia do obiektu `Service`. W zależności od wyniku formatuje i zwraca powitanie wielkimi literami, jeśli długość imienia jest parzysta, lub bez zmian, jeśli jest nieparzysta.
### Plik: Service.md
Podany kod Java definiuje klasę `Service` z dwiema metodami: `isEven(int input)` i `highComplexityMethod(int a, int b, int c)`. Metoda `isEven` sprawdza, czy podana liczba całkowita jest parzysta, natomiast metoda `highComplexityMethod` wypisuje stwierdzenia na podstawie znaków trzech liczb całkowitych.

## Spis treści
- [Client.md](Client.md)
  - **Opis:** Klasa `Client` współdziała z obiektem `Service` w celu generowania spersonalizowanych powitań na podstawie długości wprowadzonego imienia. Zapewnia, że wprowadzone imię nie jest null ani puste i deleguje sprawdzenie parzystości długości imienia do obiektu `Service`. W zależności od wyniku formatuje i zwraca powitanie wielkimi literami, jeśli długość imienia jest parzysta, lub bez zmian, jeśli jest nieparzysta.
- [Service.md](Service.md)
  - **Opis:** Klasa `Service` zapewnia dwie metody: `isEven(int input)` do sprawdzenia, czy podana liczba całkowita jest parzysta, oraz `highComplexityMethod(int a, int b, int c)` do wypisywania stwierdzeń na podstawie znaków trzech liczb całkowitych.
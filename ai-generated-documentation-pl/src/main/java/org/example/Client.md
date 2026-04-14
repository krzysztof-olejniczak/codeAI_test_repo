![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---


![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Uczyń to rzeczywistym.

---

1. Przegląd
Podany kod Java definiuje klasę `Client`, która współdziała z obiektem `Service` w celu generowania spersonalizowanych powitań na podstawie długości wprowadzonego imienia. Klasa `Client` zapewnia, że wprowadzone imię nie jest null ani puste, a następnie deleguje sprawdzenie parzystości długości imienia do obiektu `Service`. W zależności od wyniku, formatuje i zwraca powitanie wielkimi literami, jeśli długość imienia jest parzysta, lub tak jak jest, jeśli długość imienia jest nieparzysta.

2. Nazwa pakietu/modułu
`org.example`

3. Nazwa klasy/pliku
`Client.java`

4. Szczegółowa dokumentacja
   - Funkcja/Metoda 1: Konstruktor Client
     - Opis: Inicjuje nowy egzemplarz klasy `Client` z obiektem `Service`.
     - Parametry: 
       - service: Obiekt `Service` używany do sprawdzania, czy długość imienia jest parzysta.
     - Wartości zwracane: Brak
     - Ważna logika: Konstruktor przechowuje podany obiekt `Service` w zmiennej instancyjnej do późniejszego użycia.
   - Funkcja/Metoda 2: greeting(String name)
     - Opis: Generuje spersonalizowane powitanie na podstawie wprowadzonego imienia i jego długości.
     - Parametry: 
       - name: Ciąg znaków reprezentujący imię, które ma zostać pozdrowione.
     - Wartości zwracane: 
       - Ciąg znaków zawierający spersonalizowane powitanie, albo wielkimi literami, albo tak jak jest.
     - Ważna logika:
       - Waliduje wprowadzone imię, sprawdzając, czy nie jest null ani puste, rzuca wyjątek `IllegalArgumentException`, jeśli tak.
       - Sprawdza, czy długość imienia jest parzysta za pomocą obiektu `Service`.
       - Formatuje ciąg powitania i zwraca go wielkimi literami, jeśli długość imienia jest parzysta, w przeciwnym razie tak jak jest.

5. Pseudokod
```python
// Klasa: Client

// Metoda: Client(Service service)
  1. Zainicjuj zmienne
     - service: Przechowuje podany obiekt Service do późniejszego użycia.

// Metoda: greeting(String name)
  1. Sprawdź, czy nazwa jest ważna
     - Jeśli null lub puste, rzuć wyjątek IllegalArgumentException
  2. Pobierz długość nazwy
  3. Deleguj sprawdzenie parzystej długości do obiektu Service
     - Wywołaj service.isEven() z długością imienia jako parametrem
  4. Sformatuj ciąg powitania
     - Użyj String.formatted() do wstawienia imienia do szablonu powitania
  5. Określ format wyjściowy na podstawie wyniku parzystości
     - Jeśli parzyste, przekonwertuj ciąg powitania na wielkie litery
     - W przeciwnym razie pozostaw ciąg powitania bez zmian
  6. Zwróć sformatowany ciąg powitania
```
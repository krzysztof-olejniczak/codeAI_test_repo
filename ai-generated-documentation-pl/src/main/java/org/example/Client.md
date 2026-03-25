![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Dokumentacja i Kod Pseudokodu dla `Client.java`

![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Zrób to realnie.

---

## Dokumentacja i Kod Pseudokodu dla `Client.java`

**1. Podsumowanie**

Klasa `Client` demonstruje proste interakcje z obiektem `Service`. Przyjmuje obiekt `Service` jako zależność w konstruktorze i oferuje metodę `greeting`, która generuje spersonalizowane powitanie na podstawie podanego imienia. Format powitania różni się w zależności od parzystości lub nieparzystości długości imienia.

**2. Nazwa pakietu/modułu:**

`org.example`

**3. Nazwa klasy/pliku:**

`Client.java`

**4. Dokumentacja szczegółowa**

**- Klasa `Client`**

   - **Opis:** Ta klasa reprezentuje klienta, który wykorzystuje funkcjonalność dostarczoną przez obiekt `Service`. Zarządza wprowadzeniem imienia i generuje spersonalizowane powitanie na podstawie długości imienia.

   - **Konstruktor `Client(Service service)`**

     - **Opis:** Inicjalizuje nowy obiekt `Client` z podanym obiektem `Service`.
     - **Parametry:**
       - `service`: Obiekt `Service` odpowiedzialny za dostarczanie metody `isEven`.
     - **Wartości zwracane:** Brak.

   - **Metoda `greeting(String name)`**

     - **Opis:** Generuje spersonalizowane powitanie na podstawie podanego `name`.
     - **Parametry:**
       - `name`: Z łańcuchem znaków (`String`) reprezentującym imię do użycia w pozdrowieniu.
     - **Wartości zwracane:**
       - Z łańcuchem znaków (`String`) zawierającym wygenerowane powitanie.
     - **Ważne Logika:**
       - **Walidacja danych wejściowych:** Sprawdza, czy `name` jest nullem lub pusty. Jeśli tak, wyrzuca `IllegalArgumentException` z wiadomością "'name' nie może być nullem lub pustym".
       - **Współpraca z usługą:** Wywołuje metodę `isEven` obiektu `service` aby określić, czy długość `name` jest parzysta.
       - **Generowanie powitania:** Formatowanie łańcucha powitania używając podanego `name`.
       - **Zwracanie wrażliwości na wielkość liter:** Jeśli długość `name` jest parzysta, powitanie jest zwracane w formacie wielkim; w przeciwnym razie jest zwracane w formacie małym.

**5. Kod Pseudokodu**

```
// Klasa: Client

// Metoda: greeting(name)
  1. Sprawdź, czy name jest nullem lub pustym:
    - Jeśli tak, wyrzuć "IllegalArgumentException" z wiadomością "'name' nie może być nullem lub pustym".
  2. Wywołaj service.isEven(name.length()):
    - Uzyskaj wynik: isEven
  3. Uformuj łańcuch powitania: "Witaj, %s" sformatowany z name.
  4. Jeśli isEven jest prawdziwe:
    - Zwróć łańcuch powitania w formacie wielkim.
  5. W przeciwnym razie:
    - Zwróć łańcuch powitania w formacie małym.
```



**Zależności i Biblioteki:**

- Kod opiera się na klasie `Service`, która nie jest dostarczona. Ta klasa prawdopodobnie zawiera metodę `isEven`.

- **Równoważne Biblioteki:**

  - **Java:** Brak bezpośredniego odpowiednika dla klasy `Service`, ponieważ jest to niestandardowe implementacja. Możesz utworzyć oddzielną klasę z metodą `isEven`.
  - **Python:** Brak bezpośredniego odpowiednika, ale możesz zdefiniować funkcję `is_even(length)` aby wykonać to samo sprawdzenie.
  - **C++:** Brak bezpośredniego odpowiednika, ale możesz utworzyć klasę z metodą `isEven`.




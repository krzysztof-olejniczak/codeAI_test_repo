![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Dokumentacja i Kod Pseudokodu dla `Service.java`

![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Zrób to realnie.

---

**1. Podsumowanie**

Klasa `Service` zawiera dwie metody: `isEven` i `highComplexityMethod`. Metoda `isEven` określa, czy podany liczb całkowita jest parzysta, zwracając `true`, jeśli jest, a `false` w przeciwnym razie. Metoda `highComplexityMethod` analizuje trzy liczby całkowite (`a`, `b`, `c`) i wyświetla serię wiadomości w zależności od ich wartości dodatnich lub nieujemnych.

**2. Nazwa pakietu/modułu:**

`org.example`

**3. Nazwa klasy/pliku:**

`Service.java`

**4. Dokumentacja szczegółowa**

**- Klasa `Service`**

   - **Opis:** Ta klasa zawiera metody pomocnicze do sprawdzania liczb parzystych i analizowania wartości liczb całkowitych.

   - **Metoda `isEven(int input)`**

     - **Opis:** Sprawdza, czy podana liczba całkowita jest parzysta.
     - **Parametry:**
       - `input`: Liczba całkowita do sprawdzenia.
     - **Wartości zwracane:**
       - `boolean`: `true`, jeśli `input` jest parzysta, `false` w przeciwnym razie.
     - **Ważne Logika:**
       - Korzysta z operatora modulo (`%`) aby sprawdzić, czy reszta z dzielenia `input` przez 2 jest równa 0. Jeśli tak, to `input` jest parzysta.

   - **Metoda `highComplexityMethod(int a, int b, int c)`**

     - **Opis:** Analizuje znaki trzech liczb całkowitych (`a`, `b`, `c`) i wyświetla wiadomości w zależności od ich wartości.
     - **Parametry:**
       - `a`: Pierwsza liczba całkowita.
       - `b`: Druga liczba całkowita.
       - `c`: Trzecia liczba całkowita.
     - **Wartości zwracane:**
       - Brak.
     - **Ważne Logika:**
       - Korzysta z zagnieżdżonych instrukcji `if` aby sprawdzić znaki `a`, `b` i `c`.
       - Wyświetla wiadomości informujące, czy każda liczba jest dodatnia lub nieujemna.

**5. Kod Pseudokodu**

```
// Klasa: Service

// Metoda: isEven(input)
  1. Oblicz resztę z dzielenia input przez 2: remainder = input % 2
  2. Jeśli remainder jest równy 0:
    - Zwróć true
  3. W przeciwnym razie:
    - Zwróć false

// Metoda: highComplexityMethod(a, b, c)
  1. Sprawdź znak a:
    - Jeśli a jest równe 0:
      - Sprawdź znak b:
        - Jeśli b jest dodatni:
          - Sprawdź znak c:
            - Jeśli c jest dodatni:
              - Wyświetl "c jest dodatni"
            - W przeciwnym razie:
              - Wyświetl "c jest nieujemny"
        - W przeciwnym razie:
          - Wyświetl "b jest nieujemny"
          - Sprawdź znak c:
            - Jeśli c jest dodatni:
              - Wyświetl "c jest dodatni"
            - W przeciwnym razie:
              - Wyświetl "c jest nieujemny"
    - Jeśli a jest mniejsze od 0:
      - Wyświetl "a jest nieujemny"
      - Sprawdź znak b:
        - Jeśli b jest dodatni:
          - Sprawdź znak c:
            - Jeśli c jest dodatni:
              - Wyświetl "c jest dodatni"
            - W przeciwnym razie:
              - Wyświetl "c jest nieujemny"
        - W przeciwnym razie:
          - Wyświetl "b jest nieujemny"
          - Sprawdź znak c:
            - Jeśli c jest dodatni:
              - Wyświetl "c jest dodatni"
            - W przeciwnym razie:
              - Wyświetl "c jest nieujemny"
    - W przeciwnym razie:
      - Wyświetl "a jest nieujemny"
      - Sprawdź znak b:
        - Jeśli b jest dodatni:
          - Sprawdź znak c:
            - Jeśli c jest dodatni:
              - Wyświetl "c jest dodatni"
            - W przeciwnym razie:
              - Wyświetl "c jest nieujemny"
        - W przeciwnym razie:
          - Wyświetl "b jest nieujemny"
          - Sprawdź znak c:
            - Jeśli c jest dodatni:
              - Wyświetl "c jest dodatni"
            - W przeciwnym razie:
              - Wyświetl "c jest nieujemny"



```



**Zależności i Biblioteki:**

- Kod nie korzysta z żadnych zewnętrznych bibliotek.




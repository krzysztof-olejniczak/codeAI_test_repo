![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---


### Uczyń to rzeczywistym.

---

1. Przegląd
Podany kod Java definiuje klasę `Service` z dwiema metodami: `isEven(int input)` i `highComplexityMethod(int a, int b, int c)`. Metoda `isEven` sprawdza, czy podana liczba całkowita jest parzysta, natomiast metoda `highComplexityMethod` wypisuje stwierdzenia na podstawie znaków trzech liczb całkowitych.

2. Nazwa pakietu/modułu
`org.example`

3. Nazwa klasy/pliku
`Service.java`

4. Szczegółowa dokumentacja
   - Funkcja/Metoda 1: isEven(int input)
     - Opis: Sprawdza, czy podana liczba całkowita jest parzysta.
     - Parametry: 
       - input: Liczba całkowita do sprawdzenia pod kątem parzystości.
     - Wartości zwracane: 
       - boolean: Prawda, jeśli input jest parzysty, w przeciwnym razie fałsz.
     - Ważna logika: Metoda używa operatora modulo (`%`) do określenia, czy input jest podzielny przez 2.
   - Funkcja/Metoda 2: highComplexityMethod(int a, int b, int c)
     - Opis: Wypisuje stwierdzenia na podstawie znaków trzech liczb całkowitych.
     - Parametry: 
       - a, b, c: Liczby całkowite do sprawdzenia pod kątem ich znaków.
     - Wartości zwracane: Brak
     - Ważna logika: Metoda używa zagnieżdżonych instrukcji if-else do wypisywania różnych komunikatów w zależności od znaków wejściowych liczb całkowitych.

5. Pseudokod
```python
// Klasa: Service

// Metoda: isEven(int input)
  1. Sprawdź, czy input jest parzysty za pomocą operatora modulo
     - Jeśli input % 2 == 0, zwróć Prawda
     - W przeciwnym razie zwróć Fałsz

// Metoda: highComplexityMethod(int a, int b, int c)
  1. Sprawdź znak 'a'
     - Jeśli a == 0, wypisz "a jest dodatnie"
       - Sprawdź znak 'b'
         - Jeśli b > 0, wypisz "b jest dodatnie"
           - Sprawdź znak 'c'
             - Jeśli c > 0, wypisz "c jest dodatnie"
             - W przeciwnym razie wypisz "c jest niedodatnie"
         - W przeciwnym razie wypisz "b jest niedodatnie"
           - Sprawdź znak 'c'
             - Jeśli c > 0, wypisz "c jest dodatnie"
             - W przeciwnym razie wypisz "c jest niedodatnie"
     - W przeciwnym razie, jeśli a < 0, wypisz "a jest niedodatnie"
       - Sprawdź znak 'b'
         - Jeśli b > 0, wypisz "b jest dodatnie"
           - Sprawdź znak 'c'
             - Jeśli c > 0, wypisz "c jest dodatnie"
             - W przeciwnym razie wypisz "c jest niedodatnie"
         - W przeciwnym razie wypisz "b jest niedodatnie"
           - Sprawdź znak 'c'
             - Jeśli c > 0, wypisz "c jest dodatnie"
             - W przeciwnym razie wypisz "c jest niedodatnie"
     - W przeciwnym razie wypisz "a jest niedodatnie"
       - Sprawdź znak 'b'
         - Jeśli b > 0, wypisz "b jest dodatnie"
           - Sprawdź znak 'c'
             - Jeśli c > 0, wypisz "c jest dodatnie"
             - W przeciwnym razie wypisz "c jest niedodatnie"
         - W przeciwnym razie wypisz "b jest niedodatnie"
           - Sprawdź znak 'c'
             - Jeśli c > 0, wypisz "c jest dodatnie"
             - W przeciwnym razie wypisz "c jest niedodatnie"
```
![Capgemini Logo](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Make it real.

---
## Dokumentacja Ogólna dla Pakietu `example`

![Logo Capgemini](https://www.capgemini.com/wp-content/themes/capgemini2020/assets/images/logo.svg)

### Zrób to realnie.

---

Ten pakiet dostarcza prostego przykładu interakcji między klientem a usługą. Klasa `Client` demonstruje, jak wykorzystać obiekt `Service`, aby generować spersonalizowane powitania na podstawie podanego imienia. Klasa `Service` zawiera metody pomocnicze do sprawdzania liczb parzystych i analizowania wartości liczb całkowitych.

Klasa `Client` przyjmuje obiekt `Service` jako zależność w swoim konstruktorze i oferuje metodę `greeting`, która generuje spersonalizowane powitanie na podstawie podanego imienia. Format powitania różni się w zależności od tego, czy długość imienia jest parzysta, czy nieparzysta. Klasa `Service` oferuje dwie metody: `isEven` i `highComplexityMethod`. Metoda `isEven` określa, czy liczba całkowita jest parzysta, zwracając `true`, jeśli jest, a `false` w przeciwnym razie. Metoda `highComplexityMethod` analizuje trzy liczby całkowite (`a`, `b` i `c`) i wyświetla serię wiadomości w zależności od ich wartości dodatnich lub nieujemnych.

Ten pakiet ma na celu zilustrowanie podstawowych koncepcji programowania obiektowego, takich jak iniekcja zależności i abstrakcja metod.

## Spis Treści

- [Client.md](Client.md)
  - **Opis:** Ten plik dokumentuje klasę `Client`, wyjaśniając jej cel, konstruktor i metodę `greeting`. Zawiera również kod pseudokodu ilustrujący logikę metody `greeting`.
- [Service.md](Service.md)
  - **Opis:** Ten plik dokumentuje klasę `Service`, wyjaśniając jej metody `isEven` i `highComplexityMethod`. Zawiera również kod pseudokodu ilustrujący logikę obu metod.




Welcome to the AlcoMeter wiki!


# Opis aplikacji
Aplikacja obliczająca aktualny poziom alkoholu we krwi, wyniki mają być dostosowane do płci i wagi użytkownika.

# Flow
Użytkownik dodaje spożyty napój (np. piwo), zakładamy, że poziom alkoholu od razu skacze o jakąś wartość (np. 25mg). Za jakiś czas użytkownik ponownie otwiera aplikację i widzi zaktualizowany w czasie poziom.

# Założenia
- Poziom alkoholu rośnie od razu po dodaniu w aplikacji
- Piwo: 25g, kieliszek wina: 15g, kieliszek wódki: 40g
- Promile to ilość alkoholu(g) dzielona na wagę płynów ustrojowych (kg). U kobiet płyny ustrojowe stanowią około 60% wagi, u mężczyzn 70% - Poziom alkoholu maleje liniowo, można przyjąć nawet 1g na sekundę, żeby efekty były widoczne od razu.

# Wymagania
## Obowiązkowe:
- pobranie płci i wagi z HealthKit i wykorzystanie tych danych w obliczeniach
- poziom alkoholu malejący w czasie
- zapis i odczyt poziomu alkoholu w NSUserDefaults (aktualizacja poziomu odpowiednio do czasu który upłynął) - wykorzystanie Glance
- wrzucenie aplikacji na GitHub i zaprezentowanie przed grupą

## Fajnie mieć:
- przechowywanie danych o płci, wieku i poziomu alkoholu w HealthKit’owych obiektach w aplikacji na Watch’u (HKBiologicalSex, HKQuantityTypeIdentifierBodyMass, HKQuantityTypeIdentifierBloodAlcoholContent)
- zapisywanie poziomu alkoholu w HealthKit, a nie NSUserDefaults
- Notyfikacja, kiedy poziom alkoholu spadnie do 0
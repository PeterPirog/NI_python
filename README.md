# NI_python

> **Status:** Praktyczne przykłady automatyzacji aparatury pomiarowej.

## Cel i rzeczywista zawartość

Repozytorium zawiera kolejne skrypty komunikacji z przyrządami oraz własne klasy dla kalibratora Fluke 5522A i multimetru Fluke 8508A. Przykłady obejmują ustawianie napięcia, pomiar napięcia/prądu i serie pomiarów DC.

## Zakres potwierdzony w repozytorium

- numerowane przykłady od hello world do serii pomiarów
- sterowniki w `instruments/fluke5522a.py` i `instruments/fluke8508a.py`
- instrukcje producenta zapisane w `manuals`

## Gdzie leży wartość merytoryczna

- konkretna wiedza o automatyzacji wysokiej klasy aparatury metrologicznej
- może skrócić budowę procedur kalibracyjnych i służyć jako warstwa sterownika
- sekwencja przykładów dobrze pokazuje narastanie złożoności komunikacji

## Ograniczenia rzetelnej oceny

- bez wskazania interfejsu, adresowania i środowiska VISA nie da się zagwarantować odtworzenia
- operacje na realnym kalibratorze wymagają limitów bezpieczeństwa i niezależnej kontroli ustawień
- dołączone instrukcje producentów mogą mieć ograniczenia redystrybucji; brak pliku licencji dla własnego kodu

## Jak zweryfikować wartość projektu

- najpierw uruchomić identyfikację urządzenia i odczyt bez ustawiania wyjścia
- testować komendy na symulatorze lub z bezpiecznymi limitami
- porównać wyniki serii z ręcznym odczytem i zapisać niepewność oraz warunki środowiskowe

## Uwagi

Opis sporządzono na podstawie plików obecnych na domyślnej gałęzi repozytorium. Nie zakłada on funkcji, wyników ani gotowości produkcyjnej, których nie da się potwierdzić z zawartości.

Obecność kodu lub danych nie oznacza automatycznie gotowości produkcyjnej, poprawności naukowej ani prawa do redystrybucji materiałów zewnętrznych. Licencję i pochodzenie danych należy oceniać na podstawie odpowiednich plików źródłowych oraz warunków ich dostawców.

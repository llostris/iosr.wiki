# Minutki

## 20 marca

### OpenStack + Sahara - Kuba
https://docs.google.com/presentation/d/14A8U_vlGitmaLoKTY43pTpyt62VtP_m3hyVPbqy8QYE/edit?usp=sharing

W GUI OpenStacka Sahara jest dostępna pod Data Processing.
Brak możliwości provisioningu Sparka innego niż standalone, a my chcemy klaster.

### Spark - Wojtek
https://prezi.com/-rffujxv4qak/apache-spark/?utm_campaign=share&utm_medium=copy

vs Hadoop -> Spark mniej operuje na FS, bardziej w RAM

### OpenShift - Magda
https://docs.google.com/presentation/d/1ILb0Rrh9U8MgX_v0bhPgDqtGuIDHaYyBdpSa1Up3Z3k/edit?usp=sharing

Na serwerze jest OpenShift Origin, kod źródłowy na githubie.

Cartridge -> standalone/embedded

Gear
* konto użytkownika na poziomie OS
* deploy idzie do folderu

### O produkcie
* konfiguracja poprzez YML
* plik manifest cardridge’a
  * konfiguracja klastra -> na razie kilka opcji wielkości (mały/średni/duży mapowane na predefiniowane template’y Sahary), brak możliwości liniowego skalowania rozmiaru

### Organizacyjne
Skałkowski na githubie -> kornelsk
do niego wiki, github, trello

### Todo
OpenStack
* postawić klaster (2-3 VM dla Sparka)
* ogarnąć Data Source (Swift, public/private)

Spark
* zrobić prosty provisioning Sparka
* architektura Sparka
* deployment
  * ile maszyn (wynika z architektury)
  * jakie zasoby
  * jakie procesy (w kontekście Sahary)

OpenShift
* postawić pusty Cartridge
* definicja ścieżek do kontenerów Swift (?)

Ogólnoprojektowe
* doprecyzować wymagania
* zastanowić się jak zarządzać klastrami
  * kosztowne stawianie
  * kiedy niszczyć? opcje w konfiguracji? czas życia? po zakończeniu obliczeń?

## 27 marca

### Dalszy podział prac

OpenStack - Swift -> Łukasz

## 10 kwietnia

### To Do

OpenStack:
* postawić klaster ze Sparkiem standalone (obraz Ubuntu)

OpenShift:
* jak postawić klaster na OpenStacku, co jest potrzebne zeby wysłać zadanie do OpenStacka
* jak zniszczyć klaster
* submitowanie przykładowego zadania na klaster ze Sparkiem

Ogólnoprojektowe:
* doprecyzować wymagania - co musi być podane w manifeście cartridge'a?
* diagram sekwencji - jak będzie przetwarzany manifest?
* diagram architektury
* zdecydować jaki język programowania wspieramy w kontekście Sparka - Java, Python, Scala?

## 17 kwietnia

Klaster związany z cyklem życia aplikacji na OpenShift.
* przy tworzeniu aplikacji kartridż tworzy klaster przez API Sahary
* można pushować kolejne wersje aplikacji, co spowoduje wznowienie obliczeń na klastrze
* wraz z usunięciem aplikacji z OpenShift klaster jest usuwany

![](https://github.com/llostris/iosr/blob/wiki/images/20150417-diagram.jpg)

Zadania
* stworzyć kartridż w OpenShift, który będzie tworzyć klaster na OpenStacku przy użyciu API Sahary
* sprecyzować wymagania, diagramy (na wiki)
* Swift - proxy users (autoryzacja)

## 24 kwietnia

Zadania
* OpenShift tworzy klaster na Saharze (standalone)
  * i odpala job na tym klastrze (opcjonalnie)
* Sahara -> uruchamianie jobów
* Spark uruchamiany za pomocą skryptów (YARN) na maszynie
* maszyny łączą się z kontenerem Swifta

Sahara
* klaster Spark YARN powinien się dać postawić poprzez zwykły plugin do provisioningu, tylko kwestia innego użytego obrazu (stworzony przez Wojtka) // na przyszłość

## 7 maja

### OpenShift/Sahara
* instrukcja obsługi kartridża na wiki
  * tworzenie aplikacji, specyfikacja manifestu, jak uploadować (pushować?)
  * do czwartku (przed zajęciami) - godzin popołudniowych
* tworzenie klastra dopiero przy pushu (?) - zapytać się mailowo

### Sahara
* rozwiązanie kwestii buga w obrazie Sparka
  * dorzucić plik z palca/do fs obrazu
* predefiniowane == stworzone wcześniej w OpenShift template'y klastrów
  * kartridż ma korzystać z gotowych

### Swift
* skonfigurować dostęp do Swifta, na konkretnej maszynie, niekoniecznie jako zadanie

### Spark
* Wojtek
  * pojawić się, przynajmniej zdalnie

### na przyszłość
* zastanowić się nad testami
* testy integracyjne
  * skrypt automatyzujący (tworzenie, pushowanie, usuwanie kartridża)
  * testowanie połączenia ze Swiftem
  * CI
  * RHC (?)
  * zadanie typu word-count


## 22 maja

* dokończenie implementacji
  * tworzenie, niszczenie klastra
  * uruchamianie zadanie
  * ładowanie danych (np. CURL do HDFSa albo Swift)
* przygotowanie do testów integracyjnych
  * RHC
  * odtworzyć cykl życia kartridża
* Swift: test, rozproszone kopiowanie
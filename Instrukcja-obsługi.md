## Instrukcja instalacji cartridge'a
### Wersja 0.0.3

1. Należy stworzyć aplikację z webowym cartridge'm

 `rhc app create spark-test diy-0.1`
2. Należy dodać Spark Cartridge do aplikacji korzystając z manifestu cartridge'a znajdującego się w repozytorium (należy wykorzystać tzw. wersję _raw_ pliku)

 `rhc cartridge add https://raw.githubusercontent.com/llostris/iosr/cartridge/metadata/manifest.yml -a spark-test`
3. W tym momencie jeśli zalogujemy się na OpenStacka zobaczymy, że klastry tworzone przez cartridge się właśnie uruchamiają
4. Żeby usunąć wszystkie utworzone przy starcie cartridge'a obiekty należy wywołać funkcję stop w skrypcie kontrolnym, np.:

 `rhc ssh spark-test`

 `cd $OPENSHIFT_SPARK_DIR`

 `./bin/control stop`

Uwagi:
- skrypt zatrzymuje istniejący klaster przy pushu, a następnie uruchamia nowy; na ten moment brak usuwania klastrów z OpenStacka przy usuwaniu aplikacji
- jeszcze nie ma możliwości wysyłania zadań na klaster - obecnie istnieją skrypty tworzące zadanie na OpenStacku (z plikiem dostarczonym wraz z cartridge'm), jednakże nie ma zaimplementowanego jego uruchamiania
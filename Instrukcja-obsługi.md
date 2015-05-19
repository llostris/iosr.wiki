## Instrukcja instalacji cartridge'a
### Wersja 0.0.2

1. Należy stworzyć aplikację z webowym cartridge'm

 `rhc app create spark-test diy-0.1`
2. Należy dodać Spark Cartridge do aplikacji korzystając z manifestu cartridge'a znajdującego się w repozytorium (należy wykorzystać tzw. wersję _raw_ pliku)

 `rhc cartridge add https://raw.githubusercontent.com/llostris/iosr/cartridge/metadata/manifest.yml -a spark-test`
3. W tym momencie jeśli zalogujemy się na OpenStacka zobaczymy, że klastry tworzone przez cartridge się właśnie uruchamiają

Uwagi:
- skrypt zatrzymuje istniejący klaster przy pushu, a następnie uruchamia nowy; na ten moment brak usuwania klastrów z OpenStacka przy usuwaniu aplikacji
- jeszcze nie ma możliwości wysyłania zadań na klaster
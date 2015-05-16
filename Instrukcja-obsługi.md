## Instrukcja instalacji cartridge'a
### Wersja 0.0.1

1. Należy stworzyć aplikację z webowym cartridge'm

 `rhc app create spark-test diy-0.1`
2. Należy dodać Spark Cartridge do aplikacji korzystając z manifestu cartridge'a znajdującego się w repozytorium (należy wykorzystać tzw. wersję _raw_ pliku)

 `rhc cartridge add https://raw.githubusercontent.com/llostris/iosr/cartridge/metadata/manifest.yml -a spark-test`
3. W tym momencie jeśli zalogujemy się na OpenStacka zobaczymy, że klastry tworzone przez cartridge się właśnie uruchamiają

Uwagi:
- obecna wersja tworzy w systemie następujące elementy:
 - node group template (slave oraz master) - w nowszej wersji cartridge'a krok ten zostanie pominięty
 - cluster template - w nowszej wersji cartridge'a krok ten zostanie pominięty
 - cluster
- obecnie nie ma skryptu usuwającego stworzone przez cartridge elementy, należy je zatem ręcznie usunąć
- obecna wersja tworzy elementy z ustalonymi nazwami, na ten moment niemożliwe jest zatem utworzenie jednocześnie dwóch aplikacji korzystajacych z cartridge'a (w drugiej aplikacji klaster nie utworzy się ze względu na fakt, iż element o takiej nazwie już został utworzony na OpenStacku)
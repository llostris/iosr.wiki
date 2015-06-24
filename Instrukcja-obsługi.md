## Instrukcja instalacji cartridge'a
### Wersja 0.0.9

1. Należy stworzyć aplikację z webowym cartridge'm

 `rhc app create spark-test diy-0.1`
2. Należy dodać Spark Cartridge do aplikacji korzystając z manifestu cartridge'a znajdującego się w repozytorium (należy wykorzystać tzw. wersję _raw_ pliku)

 `rhc cartridge add https://raw.githubusercontent.com/llostris/iosr/cartridge/metadata/manifest.yml -a spark-test`
4. Żeby klaster się utworzył należy utworzyć manifest. W tym celu

 1. Należy wejść do katalogu aplikacji (powinien utworzyć się automatycznie przy tworzeniu aplikacji, w przeciwnym przypadku należy użyć komendy `rhc git-clone spark-test`)
 2. Sworzyć w nim plik manifest.yml oraz plik z zadaniem. 
 3. Dodajemy oba pliki do indeksu, wykonujemy commita i następnie pusha do repozytorium. 
 4. Na ekranie powinien pojawić się komunikat o tworzonych obiektach: klastrze i obiektach związanych z tworzeniem joba, a także o wysłaniu zadania na klaster. 
3. W tym momencie jeśli zalogujemy się na OpenStacka zobaczymy, że klastry tworzone przez cartridge się właśnie uruchamiają, obiekty związane z jobem zostały utworzone, a także sam job został uruchomiony i oczekuje aż klaster stanie się aktywny.
4. Żeby usunąć wszystkie utworzone przy starcie cartridge'a obiekty należy usunąć aplikację:

  `rhc app delete spark-test`

Uwagi:
- klaster i job zostaną utworzone przy pushu o ile istnieje plik manifest.yml w repozytorium aplikacji, a także podana w manifeście ścieżka do pliku wykonywalnego jest prawidłowa
- klaster jest tworzony jeden raz w trakcie cyklu życia danej aplikacji na OpenShifcie
- klastry są usuwane przy usunięciu aplikacji za pomocą komendy `rhc app delete`, **nie dzieje** się to natomiast w przypadku usuwania cartridge'a z geara (komenda `rhc cartridge remove`)
- została dodana obsługa zadań wymagających danych wejściowych i wyjściowych znajdujących się w systemie HDFS - wymaga to podania adresów HDFS w manifeście


## Schemat manifestu
### Wersja 0.0.9
Manifest jest plikiem w formacie YAML znajdującym się w głównym katalogu aplikacji.
Powinien on zawierać następujące pola:
- Cluster-Size

  Parametr definiuje wielkość klastra, który zostanie utworzony. Może być jedną z następujących wartości: XS, S, M, L, XL. 
  Np. `Cluster-Size: XS`
- Job-Main-Class

  Np. `Job-Main-Class: "org.apache.spark.examples.SparkPi"`
- Job-Binary-Path

  Ścieżka do wykonywalnego pliku z zadaniem sparkowym w głównym repozytorium aplikacji, nie uwględniając początkowego "./". 
  Np. `Job-Binary-Path: SparkPi.jar`
  oznacza plik znajdujący się w lokalizacji $OPENSHIFT_REPO_DIR/SparkPi.jar
- Openstack-Url

  Adres url instancji OpenStacka, na której ma zostać utworzony klaster.
- Openstack-Username
- Openstack-Password
- Openstack-Tenant-Name
- Neutron-Management-Network

  Identyfikator sieci, w jakiej ma zostać utworzony klaster.
- Input-Id (opcjonalnie)
  
  Adres danych wejściowych w systemie HDFS (rozpoczęty od `hdfs://`). Brak tego pola w manifeście spowoduje, że zadanie zostanie wywołane bez argumentów.
- Output-Id (opcjonalnie) 

  Adres pod którym zostanie umieszczony wynik wykonanego zadania - w systemie HDFS (rozpoczęty od `hdfs://`). Brak tego pola w manifeście spowoduje, że zadanie zostanie wywołane bez argumentów.

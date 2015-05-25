## Instrukcja instalacji cartridge'a
### Wersja 0.0.5

1. Należy stworzyć aplikację z webowym cartridge'm

 `rhc app create spark-test diy-0.1`
2. Należy dodać Spark Cartridge do aplikacji korzystając z manifestu cartridge'a znajdującego się w repozytorium (należy wykorzystać tzw. wersję _raw_ pliku)

 `rhc cartridge add https://raw.githubusercontent.com/llostris/iosr/cartridge/metadata/manifest.yml -a spark-test`
3. Zobaczymy na ekranie komunikat, że w aplikacji nie znaleziono manifestu i tworzenie klastra zostaje wstrzymane.
4. Żeby klaster się utworzył należy utworzyć manifest. W tym celu

 1. Należy wejść do katalogu aplikacji (powinien utworzyć się automatycznie przy tworzeniu aplikacji, w przeciwnym przypadku należy użyć komendy `rhc git-clone spark-test`)
 2. Sworzyć w nim plik manifest.yml. 
 3. Dodajemy plik do indeksu, wykonujemy commita i następnie pusha do repozytorium. 
 4. Na ekranie powinien pojawić się komunikat o tworzonych obiektach: klastrze i obiektach związanych z tworzeniem joba.
3. W tym momencie jeśli zalogujemy się na OpenStacka zobaczymy, że klastry tworzone przez cartridge się właśnie uruchamiają
4. Żeby usunąć wszystkie utworzone przy starcie cartridge'a obiekty należy wywołać funkcję stop w skrypcie kontrolnym, np.:

 `rhc ssh spark-test`

 `cd $OPENSHIFT_SPARK_DIR`

 `./bin/control stop`
5. Dodatkowo możemy zobaczyć jak wygląda sparsowany plik manifestu (o ile miał on jakąś zawartość):

 `cat $OPENSHIFT_SPARK_DIR/manifest.properties`

Uwagi:
- klaster i job zostaną utworzone przy pushu o ile istnieje plik manifest.yml w repozytorium aplikacji
- skrypt zatrzymuje istniejący klaster przy pushu, a następnie uruchamia nowy; na ten moment brak usuwania klastrów z OpenStacka przy usuwaniu aplikacji - trzeba to zrobić ręcznie ssh-ując się do katalogu aplikacji i wywołując komendę jak w punkcie 4 instrukcji
- na ten moment zadania testowe niestety nie kończą się sukcesem (pojawia się komunikat DONEWITHERROR)

### Wersja 0.0.6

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
- skrypt zatrzymuje istniejący klaster przy pushu, a następnie uruchamia nowy
- klastry są usuwane przy usunięciu aplikacji za pomocą komendy `rhc app delete`, **nie dzieje** się to natomiast w przypadku usuwania cartridge'a z geara (komenda `rhc cartridge remove`)
- na ten moment nie obsługiwane są zadania wymagajace argumentów wywołania lub danych wejściowych


## Schemat manifestu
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

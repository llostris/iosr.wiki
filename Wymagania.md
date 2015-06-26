## Funkcjonalne

1. System udostępnia kartridż OpenShift.
1. Kartridż umożliwia tworzenie klastra obliczeniowego Spark.
1. Kartridż będzie konfigurowalny z pliku manifest.
  1. Możliwe będzie sprecyzowanie rozmiaru klastra (ilość node'ów) poprzez plik manifest.
     Wybór rozmiaru spośród predefiniowanych wartości: small, medium, large.
  1. Możliwe będzie sprecyzowania adresu, pod którym rezydować będą dane (Swift).
1. Cykl życia klastra uzależniony od cyklu życia kartridża.
1. Istnieje możliwość wykorzystania klastra do obliczeń kilkukrotnie poprzez wielokrotne pushowanie do kartridża.


## Niefunkcjonalne

1. Manifest w formacie YAML
**Magdalena Strzoda**
- stworzenie cartridge'a do OpenShifta (branch cartridge)
  - logowanie poprzez Identity REST API
  - tworzenie i usuwanie klastrów (Sahara REST API)
  - tworzenie i usuwanie obiektów związanych z jobami (job binary internal, job binary, job, job execution) - Sahara EDP REST API
    - joby: bezargumentowe, z danymi z HDFS
  - schemat manifestu
    - parsowanie manifestu
- stworzenie zestawu prostych skryptów ułatwiających testowanie cartridge'a - tworzenie aplikacji, push do repozytorium, stworzenie klastra i joba, usunięcie aplikacji (branch tests)

**Jakub Sawicki**
- konfiguracja OpenStacka
- stworzenie cluster template'ów wykorzystywanych przez cartridge
- stworzenie przykładowych danych w formacie JSON wysyłanych przy użyciu Sahara REST API przy tworzeniu obiektów: cluster, cluster template, node group, node template (branch sahara-api-poc)
- uruchamianie jobów z danymi z HDFS
- plugin do Sahary

**Wojciech Jarosz**
- stworzenie obrazu maszyny wirtualnej ze Sparkiem (działającym na Yarnie)
- plugin do Sahary
- krótkie sprawozdanie: [Link](https://github.com/llostris/iosr/raw/wiki/sprawozdanie_wjarosz.pdf)

**Łukasz Sękalski**
- konfiguracja Swifta na maszynie wirtualnej
- połączenie ze Swiftem
- tworzenie joba ze Swiftem
- plugin do Sahary
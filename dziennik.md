# Dziennik pracy
## Blok 1

W bloku 1 przygotowałam środowisko pracy w maszynie wirtualnej
za pomocą programu Vagrant.

Powtórzyłam podstawowe polecenia systemu Linux oraz tworzenie środowisk conda z różnymi programami.
Zrobiłam także wyznaczone zadania dotyczące także pętli, skryptów. 

Pomyślnie skonfigurowałam dostęp SSH do klastra WCSS BEM2. Działa poprawnie.

## Blok 2
### Ćwiczenie 2.1
2.1

2) Wynik sprawdzenia sumy MD5:
e7b37e5bb577dfa668be43f44a3419e3  sample_data.zip
Suma jest zgodna z plikiem sample_data.zip.md5.

4) Katalog reads zajmuje 114 MB, a katalog refs 76 MB.
W katalogu reads znajduje się 12 plików FASTQ. Średnio jeden plik FASTQ zajmuje: (114/12) 9.50.

### Ćwiczenie 2.2

1) Wszystkie pary R1 i R2 mają tyle samo odczytów. HBR_1: 118571, HBR_2: 144826, HBR_3: 129786, a dla UHR_1: 227392, UHR_2: 162373, UHR_3: 185442.

2) Wszystkie odczyty mają taką samą długość: 100.

3) Dla próbki UHR_1 odczytów R1 i R2 potwierdzono zgodność identyfikatorów. 

4) Chromosom 22 ma długość 50818468, w tym 11658691 litery N, ok. 22,9% całej sekwencji. 

5) Zakres długości transkryptów ERCC, od 273 (ERCC-00077) do 2022 pz (ERCC-00033 i ERCC-00104).

6) 22.gtf opisuje 1371 genów. Trzy najliczniejsze to: protein coding (438), lincRNA (167), processed pseudogene (155).

7) plik 22.gtf zawiera hierarchię cech (gene, transcript, exon, CDS, UTR, start kodon, stop kodon, selenocysteine), natomiast ERCC92.gtf zawiera wyłącznie 92 wpisy typu exon (po jednym na każdy syntetyczny transkrypt), ponieważ wyłącznie sztuczne transkrypty kontrolne, których sekwencje są znane i nie wymagają bardziej szczegółowej anotacji.



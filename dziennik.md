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


### Ćwiczenie 2.3

1) Znak 'F' koduje jakość Q=37 (70-33), ':' jakość Q=25 (58-33), a ',' Q=11 (44-33).

2) Liczba odczytów ze średnią jakością poniżej 30: 33

3) Najczęściej występujący znak w 1000 odczytach to 'J' występuje 25804 razy. Odpowiada jakości Q41.


### Ćwiczenie 2.4

1) Nieprawidłowości: Per base sequence content. Ostrzeżenia: Per sequence GC content, Sequence Duplication Levels, Overrepresented sequences.

2) Czy to prawdziwy problem, czy oczekiwana cecha danych RNA-seq?

* Per base sequence content - oczekiwana cecha RNA-seq, ponieważ nierównomierny udział nukleotydów na pierwszych 10-12 pozycjach odczytu wynika z zastosowania losowych starterów heksamerowych podczas syntezy cDNA

* Per sequence GC content - na wykresie widoczne są dodatkowe piki, które mogą wynikać z różnej zawartości GC w silnie eksprymowanych transkryptach. Mogą jednak również wskazywać na zanieczyszczenie próbki.

* Sequence Duplication Levels - wysoki poziom duplikacji jest w RNA-seq normalny, , ponieważ geny o wysokiej ekspresji mogą generować wiele identycznych odczytów

* Overrepresented sequences - RNA-seq mogą występować bardzo liczne sekwencje pochodzące z silnie eksprymowanych genów lub rRNA.
Nie musi to oznaczać problemu z próbką, o ile nie są to sekwencje adapterów.

3) Odczyt R2 ma zwykle niższą jakość niż R1, szczególnie na końcu 3’, ponieważ jest sekwencjonowany w drugiej kolejności, 
gdy odczynniki są już częściowo zużyte, a narastające defazowanie osłabia sygnał fluorescencyjny.


### Ćwiczenie 2.5

Odpowiedzi zapisano do blok2/wnioski_qc.md.

### Ćwiczenie 2.6

1) Przetestowano skrypt - zadziałał poprawnie. 

2) Dodano skrypt, raport MultiQC, i plik wnioski_qc.md. 

3) Dane UHR i HBR pobrałam z materiałów do ćwiczeń na classromie. Były to dane: 
HBR (tkanka mózgowa) oraz UHR (mieszanina linii komórek nowotworowych z różnych tkanek. 
Pliki FASTQ RNA-seq paired-end oraz pliki referencyjne zostały sprawdzone za pomocą sumy kontrolnej MD5, która była zgodna.
Przed rozpoczęciem analizy sprawdziłam również rozmiary plików, liczbę odczytów w 
poszczególnych próbkach oraz zgodność liczby odczytów R1 i R2, identyfikatory odczytów w parach oraz zawartość plików anotacji GTF. 
Przeanalizowałam następnie znaki jakości w plikach FASTQ.
Zgodnie z instrukcją dalszą przeprowadziłam fastp.
Zastosowałam automatyczne wykrywanie adapterów (--detect_adapter_for_pe), 
przycinanie końców odczytów na podstawie jakości (--cut_tail), 
ustawiłam minimalną średnią jakość na Q20 (--cut_mean_quality 20), 
próg jakości pojedynczej zasady na Q20 (--qualified_quality_phred 20) 
oraz minimalną długość odczytu na 50 nukleotydów (--length_required 50). 
Do analizy użyłam 4 wątków.
Kolejno wykonałam FastQC i MultiQC, gdzie wyniki zebrane zostały do raportu zbiorczego.
Potok wykonanych operacji został zapisany w skrypcie qc.sh.

4) Wypchnięto zmiany na GitHubie.

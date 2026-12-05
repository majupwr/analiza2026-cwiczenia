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


## Blok 3

### Ćwiczenie 3.1

1) Utworzyłam i aktywowałam środowisko align, zawierjące narzędzia HISAT2 i samtools.

2) W repozytorium dla bloku 3 powstały katalogi skrypty i raporty.

3) Zainstalowane wersjeL
- HISAT2 2.2.3
- samtools 1.25

### Ćwiczenie 3.2

1) Zbudowano połączoną referencję i indeks zgodnie z punktami 5.1-5.3. Liczba sekwencji w genome.fa to 93.

2) Plik .ss ma 7605 linii, a plik .exon 6603.

3) Katalog `wyniki/blok3/{refs,bam,logs}` zajmuje 156M.

### Ćwiczenie 3.3

1) Próbkę HBR_1 zmapowano według komend z instrukcji programem HISAT2 do 
połączonej referencji chromosomu 22 i sekwencji ERCC. 
Wynik zapisano w posortowanym pliku BAM, a następnie utworzono jego indeks (.bai).

2) Wyniki

**HISAT2** 
* liczba par odczytów: 117 079,
* odsetek zmapowanych: 99.92%,
* odsetek *properly paired*: 99.24%.


**flagstat**
* liczba par odczytów: 117 079,
* odsetek zmapowanych: 99.92%,
* odsetek *properly paired*: 99.86%.


3) Wyniki są spójne. Niewielka różnica wynika ze sposobu klasyfikowania
i zliczania odczytów.

### Ćwiczenie 3.4

1) Odczyty:
* Pozycja 15784998, CIGAR:60M2114N40M, przerwa 2114 pz w genomie (intron)
* Pozycja 15785022, CIGAR:36M3527N64M, przerwa 3537 pz w genomie (intron)
* Pozycja 15788613, CIGAR:87M120N13M, przerwa 120 pz w genomie (intron)

2) HBR_1.bam ma 23444 rekordów z N w CIGAR.

3) Najkrótsza przerwa N w pierwszej setce odczytów to 82 nt, a najdłuższa 19720 nt.

### Ćwiczenie 3.5

Uruchomiono skrypt `mapuj.sh`, wykonujący mapowanie przyciętych odczytów
próbek za pomocą HISAT2. Wyniki zostały zapisane w plikach BAM, a następnie posortowane,
zaindeksowane za pomocą samtools.
Wyniki i wnioski zapisano w osobnym pliku `blok3/wnioski_mapowanie.md`.


### Ćwiczenia 3.6

Zweryfikowano w IGV referencję GFT oraz BAM HBR i UHR z końcówką _1.


### Ćwiczenia 3.7

Skrypt 'mapuj.sh' zadziałał bez błędu. Do repozytorium dodano skrypt, 
raport MultiQC i wnioski.

Wejściem do mapowania były przycięte pliki FASTQ z bloku 2, analizowano
6 próbek, dla każdej dwa pliki R1 i R2.
Indeks HISAT2 przygotowano na podstawie połączonej referencji chromosomu 
22 i sekwencji ERCC92. Połączono również odpowiadające im pliki GTF. 
Z adnotacji wyodrębniono miejsca splicingowe i eksony, a następnie 
zbudowano indeks.

Jakość mapowania oceniono na podstawie HISAT2, samtools i MultiQC. 
Około 99% odczytów zostało zmapowanych. 
Próbki HBR miały niewiele wyższy odsetek poprawnie sparowanych odczytów niż UHR.

### Ćwiczenia 3.8

Zbudowane zostało środowisko conda o nazwie star, zawierające narzędzia STAR i samtools.
Wersja STAR: 2.7.10b.

Parametry dla indeks star:
* Użyto połączonej referencji chr22 i ERCC92 oraz odpowiadającej jej adnotacji GTF, tak jak przy HISAT2.
* Parametr `--sjdbOverhang` ustawiono na 99, ponieważ maksymalna długość
 przyciętych odczytów wynosiła 100 nt.
* Parametr `--genomeSAindexNbases` ustawiono na 11, zgodnie ze wzorem 
z instrukcji i długością referencji wynoszącą 50 901 224 zasad.

Próbki zmapowano skryptem `mapuj_star.sh`. Wnioski zapisano w 
`blok3/wnioski_mapowanie.md`.

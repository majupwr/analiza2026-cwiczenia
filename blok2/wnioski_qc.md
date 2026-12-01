# Ćwiczenie 2.5

1) 

| Próbka | Odczyty po filtrowaniu |
|---|---:|
| HBR_1 | 98,7% |
| HBR_2 | 98,5% |
| HBR_3 | 99,1% |
| UHR_1 | 98,3% |
| UHR_2 | 98,2% |
| UHR_3 | 97,7% |

Najwięcej odczytów straciła próbka UHR_3. Przeszło w niej 97.7% odczytów, a 2.3% zostało odrzuconych. 
Główną przyczyną były odczyty zbyt krótkie (2.2%).

2) W surowych danych zawartość adapterów wynosiła około 0.12-0.13%. 
Po przycięciu zmniejszyła się do około 0.1%. fastp ograniczył zawartość adapterów, ale nie usunął ich całkowicie.

3) Przed przycięciem odczyty miały jednakową długość 100 nukleotydów.
Po przycięciu większość zachowała długość około 98-100 nt, natomiast część została skrócona w wyniku usuwania końcówek o niskiej jakości, fragemntów zawierających adaptery.
Zgodnie z komenda odczyty krótsze niż 50 zostały odrzucone.

4) Próbka UHR_3 nieznacznie odstaje od pozostałych, ponieważ ma najniższy odsetek odczytów, które przeszły filtrowanie (97.7%), oraz najwyższy poziom duplikacji wśród próbek fastp (13.8%). 
Widoczna jest niewielka różnica między grupami UHR i HBR: próbki UHR mają nieco wyższy poziom duplikacji i nieco niższą zawartość GC. 
Różnice nie są jednak duże i nie wskazują na poważne problemy z jakością danych.  

5) Dane mogą zostać wykorzystane do mapowania, ponieważ ponad 97% odczytów z każdej próbki przeszło filtrowanie fastp.
Zawartość adapterów po przycięciu była bardzo niska, a większość odczytów zachowała długość zbliżoną do pierwotnych 100 nukleotydów.
Z punktu 4 widać, że nie występowały duże różnice między próbkami.

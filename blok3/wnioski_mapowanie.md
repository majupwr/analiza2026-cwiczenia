# Wnioski z mapowania

## Ćwiczenie 3.5

| Próbka | Overall alignment (HISAT2) | Properly paired (samtools flagstat) |
|---|---:|---:|
| HBR_1 | 99.92% | 99.86% |
| HBR_2 | 99.92% | 99.87% |
| HBR_3 | 99.92% | 99.87% |
| UHR_1 | 99.89% | 99.64% |
| UHR_2 | 99.90% | 99.70% |
| UHR_3 | 99.90% | 99.68% |


Wszystkie próbki uzyskały zarówno wysoki odsetek mapowania, jak i poprawnie
sparowanych odczytów, powyżej 99%. Dla próbki UHR_1 wartość 
*properly paired* była nieco niższa - 99.64%. Jednak różnice pomiędzy próbkami 
były niewielkie. Próbki mogą być wykorzystane do dalszej analizy.

## Ćwiczenie 3.6 

### IGV

Wybrany gen to chr22:23,177,704-23,320,037 - BCR na chromosomie 22.
W obu próbkach HBR i UHR z końcówką 1 są widoczne odczyty pokrywające eksony
oraz przerwy odpowiadające intronom. 
Dokładnie to łuki czerwone odpowiadają odczytom obejmującym połączenia między eksonami.
IGV pokazuje wyższy zakres pokrycia dla UHR (skala do 35) niż dla HBR (do 24).

### samtools view

IGV zadziałało dlatego samtools view nie było konieczne do przeprowadzenia.

# Ćwiczenie 3.8

| Próbka | HISAT2 – zmapowane | STAR – zmapowane | HISAT2 – properly paired | STAR – properly paired |
|---|---:|---:|---:|---:|
| HBR_1 | 99.92% | 99.95% | 99.86% | 99.95% |
| HBR_2 | 99.92% | 99.95% | 99.87% | 99.96% |
| HBR_3 | 99.92% | 99.96% | 99.87% | 99.96% |
| UHR_1 | 99.89% | 99.96% | 99.64% | 99.96% |
| UHR_2 | 99.90% | 99.96% | 99.70% | 99.95% |
| UHR_3 | 99.90% | 99.95% | 99.68% | 99.95% |

Oba programy uzyskały bardzo wysokie odsetki mapowania (powyżej 99.8%).
W obu przypadkach próbki HBR charakteryzowały się nieznacznie wyższym 
odsetkiem poprawnie sparowanych odczytów niż próbki UHR.
Wnioski o jakości bibliotek są zgodne. 

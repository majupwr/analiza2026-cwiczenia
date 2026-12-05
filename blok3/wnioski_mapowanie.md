# Wnioski z mapowania

## Tabela z ćwiczenia 3.5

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

###IGV

Wybrany gen to chr22:23,177,704-23,320,037 - BCR na chromosomie 22.
W obu próbkach HBR i UHR z końcówką 1 są widoczne odczyty pokrywające eksony
oraz przerwy odpowiadające intronom. 
Dokładnie to łuki czerwone odpowiadają odczytom obejmującym połączenia między eksonami.
IGV pokazuje wyższy zakres pokrycia dla UHR (skala do 35) niż dla HBR (do 24).

###samtools view

IGV zadziałało dlatego samtools view nie było konieczne do przeprowadzenia.


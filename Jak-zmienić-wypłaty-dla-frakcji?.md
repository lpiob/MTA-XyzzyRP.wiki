local wyplata=v.dutytime/wyplata_minuty*v.payout

Tak wygląda skrypt nadający wypłatę w urzędzie, czyli jeżeli sierżant ma wpisane, że jego wypłata to 50 $, to za 30 minut pracy dostaje 75$. Ponieważ skrypt bierze pod uwagę pełną kwotę (50$ + jej połowę, czyli 25$). Czyli wypłatą na 30 minut jest 1,5 wypłaty ustalonej w bazie danych.

Wypłaty ustala się w bazie danych, w tabeli lss_faction_ranks, kolumna ostatnia - payout_share.

### Tekst by: Dok34
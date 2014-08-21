Frakcje są zdefiniowane w bazie danych w tabelach lss_faction, lss_faction_ranks, lss_faction_skins, itd.

Liderzy frakcji mają możliwość dodawania osób do frakcji za pomocą GUI dostępnych na serwerze, przykładowo szef policji może to zrobić w markerze na komisariacie.

Pierwszą osobę do frakcji należy dodać ręcznie.

Aby to zrobić należy:

1. W tabeli lss_faction odnaleźć id pożądanej frakcji - np. policja - faction_id=2

2. W tabeli lss_faction_ranks odnaleźć id pożądanej rangi - np. szef policji - faction_id=2, rank_id=8

3. W tabeli lss_character_factions należy dodać nowy rekord zawierający: faction_id=2, rank=8 oraz character_id bedący id postaci. Id postaci można odczytać z tabeli lss_characters lub na serwerze za pomocą komendy /pinfo.

Po dodaniu tego wiersza wskazany gracz będzie posiadał tą rangę w tej frakcji i będzie mógł dodawać pozostałe osoby za pomocą GUI na serwerze.

To, w których miejscach znajdują się markery oraz kto może nimi zarządzać znajduje się w zasobie lss-frakcje: https://github.com/lpiob/MTA-XyzzyRP/blob/master/resources/%5BXyzzyRP%5D/lss-frakcje/frakcje_zarzadzanie_c.lua#L14 - pole minrank określa od której id rangi można korzystać z markera.

A tutaj filmik jak dodać się do frakcji. https://www.youtube.com/watch?v=9cf4I7rYBng&feature=youtu.be
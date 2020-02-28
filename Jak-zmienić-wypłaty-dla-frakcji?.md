# Skrypt odpowiadający za wypłaty w frakcjach

[https://github.com/lpiob/MTA-XyzzyRP/blob/9d0e2a1cb4b788781d387157b57b33b8d19db63d/resources/%5BXyzzyRP%5D/%5Bobiekty%5D/lss-urzadmiasta/zasilki.lua#L195](https://github.com/lpiob/MTA-XyzzyRP/blob/9d0e2a1cb4b788781d387157b57b33b8d19db63d/resources/%5BXyzzyRP%5D/%5Bobiekty%5D/lss-urzadmiasta/zasilki.lua#L195)


# Jak rozliczane są wypłaty
`local wyplata_minuty=30` - oznacza że stawka jest półgodzinna (30 minut)

`v.dutytime/wyplata_minuty*v.payout `oznacza to że ilość służby (np. 120 minut) jest dzielona przez to co ile jest 'naliczana' wypłata i mnożona przez to ile gracz zarabia

Wypłaty ustala się w bazie danych, w tabeli lss_faction_ranks, kolumna ostatnia - payout_share.

# Przykład:

Stopień Starszy strażak ma ustawiony np. 100$ payout_share. Przepracował on 300 minut (5 godzin)
Jego wypłata będzie wynosić 1000$ 
`300/30*100`



### Tekst by: marekra3
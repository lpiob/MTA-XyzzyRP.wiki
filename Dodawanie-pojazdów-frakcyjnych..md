# Jak dodać pojazd do frakcji

Zakładając że już utworzyliśmy pojazd (jeżeli nie to link [tutaj](https://github.com/lpiob/MTA-XyzzyRP/wiki/Jak-zespawnowa%C4%87-pierwsze-auta))

1. Aby dodać pojazd frakcyjny musimy wejść do naszej bazy mysql.
2. Znajdź tabelę lss_faction i zapisz sobie ID danej frakcji (dla przykładu Policja ma id 2). 
3. Przechodzimy do tabeli lss_vehicles i szukamy pojazdu który chcemy dopisać do wspomnianej policji.
4. W kolumnie owning_faction wpisujemy id frakcji (czyli to nasze 2) do której ma być przypisany pojazd.  
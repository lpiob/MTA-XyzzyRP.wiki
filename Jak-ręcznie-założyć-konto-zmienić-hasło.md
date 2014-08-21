W tabeli lss_users znajduje się jeden przykładowy użytkownik. Aby dodać kolejnego wystarczy dodać tam kolejny rekord i wprowadzić login, dowolny hash, email oraz 1 w kolumnie quiz.

Aby ustawić hasło dla tego konta, należy wykonać zapytanie (zakładając że konto ma id 2):

    UPDATE lss_users SET hash=MD5(CONCAT(LOWER(login),'MRFX_01','tu_wpisz_nowe_haslo')) WHERE id=2;

Postać należy dodać w tabeli lss_characters opierając się na dodanej już postaci.

A tutaj filmik jak założyć konto, postać i zmienić hasło do konta. 
https://www.youtube.com/watch?v=t9lerizy-gI&feature=youtu.be
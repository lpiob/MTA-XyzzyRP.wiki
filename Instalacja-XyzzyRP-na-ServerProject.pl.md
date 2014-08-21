# Rejestracja konta, utworzenie serwerów

Filmik pomocny: https://www.youtube.com/watch?v=iBPhDlKEoeg&feature=youtu.be  (Wersja bez muzyki, jutro dodam z muzyką.)

Konto rejestrujemy pod adresem: https://admin.serverproject.pl/register.php

![Rejestracja konta](http://i.imgur.com/UR77u7z.png)

Odbieramy e-mail z hasłem i logujemy się na swoje konto

W zakładce 'zamówienie > utwórz nowe zamówienie' tworzymy nowy serwer:

![Tworzenie serwera](http://i.imgur.com/gSnL0gL.png)

Po złożeniu zamówienia serwery są tworzone a my musimy je opłacić:

![Utworzone serwery](http://i.imgur.com/KlczPuL.png)

Opłacamy je i instalujemy, po czym przystępujemy do instalacji bazy danych.

# Instalacja bazy danych

W panelu SP otwieramy szczegóły naszej bazy danych i koniecznie spisujemy sobie adres bazy danych, login i hasło:

![Dane bazy danych](http://i.imgur.com/0dL3Qpg.png)

Klikamy w link phpmyadmin i logujemy się za pomocą tych danych. Po zalogowaniu klikamy w naszą bazę danych po lewej stronie, po prawej w zakładkę import, wybierz plik i wskazujemy plik schema/xyzzyrp.sql który znajduje się w tym repozytorium, przycisk wykonaj i gotowe.

# Wgranie plików na serwer

Podczas instalacji serwera MTA należy wybrać najnowszą dostępną wersje serwera. Po zainstalowaniu i wejściu w szczegóły notujemy sobie dane dostępowe do serwera FTP:

![Dane dostępowe do serwera FTP](http://i.imgur.com/H18pezw.png)

Po czym łączymy się tam naszym ulubionym klientem FTP i:

1. Usuwamy katalog mods/deathmatch/resources albo zmieniamy mu nazwe na mods/deathmatch/resources-old

2. Wgrywamy katalog resources/ z repozytorium do katalogu mods/deathmatch/resources/ na FTP

![Wgrywanie za pomocą najlepszego na świecie klienta FTP](http://i.imgur.com/E1rApf2.png)

3. Katalog modules/ z repozytorium wgrywany do katalogu mods/deathmatch/modules/

4. Wgrywamy plik mtaserver.conf z repozytorium w miejsce tego, który znajduje się na FTP. W przypadku hostingu ServerProject mamy o tyle fajną sytuację, że nie musimy się przejmować wpisywaniem adresów ip i innych ustawień - zostanie to zrobione automatycznie przy starcie serwera.

5. Pliki acl.xml i internal.db z katalogu opt/ przegrywamy od razu do mods/deathmatch/. Plik internal.db zawiera jednego użytkownika - login root hasło tester. Hasło te trzeba będzie zmienić w następnych krokach.

6. Edytujemy pliki mods/deathmatch/resources/[XyzzyRP]/DB/sql.lua oraz mods/deathmatch/resources/[XyzzyRP]/DB2/sql.lua i wprowadzamy tam spisane wcześniej dane do bazy danych.

DB/sql.lua:
![DB/sql.lua](http://i.imgur.com/HOKxCV0.png)

DB2/sql.lua
![DB2/sql.lua](http://i.imgur.com/3Z6nmfm.png)

7. Plik modules/mta_mysql.so z repozytorium umieszczamy w mods/deatchmatch/modules/mta_mysql.so na koncie FTP.

8. Uruchamiamy serwer i dodajemy go do klienta MTA.

![Serwer on-line](http://i.imgur.com/9RowhEQ.png)

![On-line na liscie serwerów](http://i.imgur.com/h4ui5iT.png)

# Pierwsze kroki po instalacji

Konto testowe in-game:
> login tester haslo tester

Konto z pełnymi uprawnieniami w ACL:
> /login root tester

Zmiana hasła konta w ACL:
> /chgpass root nowe_haslo

Dodanie nowych użytkowników (administratorzy, support)
> /addaccount login hasło

Przypisanie ich do ACLi należy dokonać z przeglądarki internetowej lub ręcznie edytująć plik acl.xml. Domyślnie są już tam potworzone grupy Support i Administrator.

Zaraz po instalacji gamemoda należy zająć się instalacją panelu WWW który pozwoli na rejestrację kont i tworzenie postaci.

Ewentualne pytania odnośnie instalacji i dalszego supportu serwera proszę zadawać TYLKO pod adresem https://github.com/lpiob/MTA-XyzzyRP/issues

Mile widziana pomoc przy wsparciu dla innych użytkowników tego gamemodu jak, tworzenie dokumentacji jak i rozwój kodu.
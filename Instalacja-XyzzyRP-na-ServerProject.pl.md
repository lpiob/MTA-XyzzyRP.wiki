# Rejestracja konta, utworzenie serwerów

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

4. Łączymy pliki mtaserver.conf z repozytorium z tym który znajduje się w FTP. Należy zachować podany adres IP, port serwera oraz port HTTP.

5. Edytujemy pliki mods/deathmatch/resources/[XyzzyRP]/DB/sql.lua oraz mods/deathmatch/resources/[XyzzyRP]/DB2/sql.lua i wprowadzamy tam spisane wcześniej dane do bazy danych.
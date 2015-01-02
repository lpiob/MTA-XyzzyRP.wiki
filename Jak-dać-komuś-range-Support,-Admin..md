Aby dać komuś range Admin lub support w pierwszej kolejności musimy stworzyć specjalne konto, aby to zrobić musimy wpisać komendę:

> /addaccount <login> <hasło>

> Przykładowo: /addaccount druch5 1234

Po dodaniu konta możemy się na nie zalogować, ale nie będzie na nim rangi.

Logujemy się komendą:

> /login <login> <hasło>

> Przykładowo: /login druch5 1234

Aby nadać range dla konta musimy wejść do plików serwera, jeśli serwer jest na hostingu łączymy się za pomocą klienta ftp.

Następnie uruchamiamy plik /mods/deathmatch/acl.xml dowolnym edytorem tekstu. Najlepiej programem "Notepad ++"

Szukamy interesującej nas rangi:

    </group>
    <group name="Admin">`
        <acl name="Admin"></acl>
        <acl name="RPC"></acl>
        <acl name="Support"></acl>
        <acl name="Administrator"></acl>
        <object name="user.root"></object>
        <object name="resource.admin"></object>
        <object name="resource.webadmin"></object>
    </group>

Następnie dopisujemy linijkę:

        `<object name="user.loginkonta"></object>`

Przykładowo:

        `<object name="user.druch5"></object>`

Po wykonaniu tych czynności zapisujemy plik i logujemy się na serwer.


Oto lista komend związanych z kontami.

> /addaccount <login> <hasło> Dodanie nowego konta

> /register <login> <hasło> - Rejerstracja

> /chgpass <login> <nowehasło> - Zmiana hasła

> /logout - Wylogowanie
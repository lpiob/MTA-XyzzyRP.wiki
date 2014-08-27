**/toggle ooc** - wyłączenie/włączenie chatu OOC (tego spod O).<br>


**/booc** <id/nick> <czas> <jednostka:m/h/d> <powod> - blokuje czat OOC danej osobie na podany okres czasu (minuty,godziny,dni). Po minieciu czasu gracz musi zrobic reconnect aby moc skorzystac z czatu OOC. Przykład użycia: /muteooc shawn 5 d Nie umiesz korzystać z czatu OOC<br>


**/bbicia** <id/nick> <czas> <jednostka:m/h/d> <powod> - blokuje bicie/atak danej osobie na podany okres czasu (minuty,godziny,dni). Po minieciu czasu gracz musi zrobic reconnect.<br>


**/bpm** <id/nick> <czas> <jednostka:m/h/d> <powod> - blokuje PM danej osobie na podany okres czasu (minuty,godziny,dni). Po minieciu czasu gracz musi zrobic reconnect.<br>


**/baj** <id/nick> <czas w minutach> <powod> - wsadza gracza do AJ na wskazany okres czasu. AJ obowiązuje równiez po /reconnect, gracz musi byc aktywny w grze aby czas AJ mu minął.<br>


**/r** <tekst> - komunikat na czacie, w zielonym kolorze, widoczny dla wszystkich graczy.


**/ck** <id/nick> <powod> - uśmierca gracza. Powód musi być podany i musi odzwierciedlać faktyczny powód śmierci postaci np. "Wykrwawiła się na śmierć.". Powody bedą później możliwe do przeglądniecia na naszych stronach, więc niedopuszczalne jest podawanie powodów typu "ssij".


**/kick** <id/nick> [powod] - wykopuje gracza, powód jest widoczny dla każdego.


**/eq** <id/nick> - pokazuje inwentarz danego gracza.


**/skin** <id/nick> <id> - zmienia danemu graczowi skin (na stałe). Macie obowiazek sprawdzic czy gracz nie zmienai przypadkiem plci lub koloru skory. Nie mozna pozwalac graczom na zmiane skinu na żądanie.


**/cl** <id/nick> - usuwa raport na podany id/nick z listy raportów - używać po rozpatrzeniu danego raportu.


**/unbw** <id/nick> - usuwa BW u danego gracza.


**/spec** [ID/Nick] - Specowanie gracza.


**/specoff**


**/ls** - przenosi do Verona Beach - potrzebne po /specoff


**/th** [ID/Nick] - teleport gracza do mnie - do unstucka graczy zbugowanych.


**/tt** [ID/Nick] - teleport do gracza.


**/stt** [ID/Nick] - Szpieg-Teleport - teleportowanie się do gracza w odległości 50ciu metrów.


**/ttv** <id pojazdu> - przenosi do pojazdu o podanym ID


**/vehreload** <ID Pojazdu> - przeładowuje podany pojazd i stawia go zawsze poziomo na kołach.


**/veh.info** <id pojazdu> - prezentuje informacje o pojeździe


**/ucho** - wyłącza/włącza podgląd czatów.


**/inv** - włącza/wyłącza niewidzialność. Nie widać postaci, nametagu. Widać broń (!) więc nie powinno sie wtedy żadnej nosić, widać cień pod postacią, słychać jej kroki oraz widać to co napisze na czacie IC.


**/warn** [ID/Nick] [Powód] - Ostrzeżenie gracza o danym nicku / id z odpowiednim powodem. Warny obecnie się nie zbierają, są tylko wizualnym powiadomieniem.


**/unwarn** [ID/Nick] - Usuwanie warna gracza o danym nicku / id po apelacji na forum


**/heal** [ID/Nick] - ulecza osobę, o podanym ID.


**/sp** - Zapisuje pozycje


**/lp** - wczytuje zapisaną pozycje (( teleport do zapisanego miejsca ))


**/cenapojazdu** <id/model>


**/pinfo** <id/nick> - podaje nam informacje o graczu, w tym login z forum.


**/sshot** <id/nick> - Ukazuje nam się na ekranie to co widzi dany gracz.


**/doo** <czas w sekundach> <tekst> - Pokazuje komunikat wszystkim na serwerze przez określony czas (komunikat IC np. opis otoczenia, warunki pogodowe).


**/podpalacz** - Tworzy na terenie nas otaczającym pożar.


**/sluzby** - pokazuje czlonkow grakcji publicznych ktorzy sa obecnie online i na sluzbie.



## Banowanie:

**/ban** [ID/Nick] [Czas] [Powód] - banuje gracza o danym nicku / Id na określony czas oraz z odpowiednim Powodem.


Komenda do banowania:
_**/ban <id/nick> <okres czasu> <jednostka:m/h/d> <powod>**_


Przykłady użycia:
Ban na 5 minut:
_**/ban Euler 5 m Bluzgi OOC, ochłoń.**_


Ban na 4 godziny:
_**/ban Euler 4 h HWDP pod komisariatem policji, bez zastosowania jakiejkolwiek akcji**_


Ban na miesiąc czasu:
**_/ban Euler 30 d Ciągłe NON-RP, brak reakcji na upomnienia._**


## Uwagi odnośnie banowania:

    Ban to ostateczność, stosujcie go tylko w przypadkach gdy wyczerpaliście wszystkie inne kary. Niedopuszczalne jest banowanie gracza z błahych powodów, bez uprzedniego ostrzeżenia go.
    Powód bana jest nie tylko dla osoby zbanowanej, ale także dla innych graczy - aby widząc bana dowiadywali się, czego mają nie robić. Informacja o powodzie bana, a także o loginie osoby banującej pokazywana jest innym graczom a także zbanowanym.
    Niedopuszczalne są powody banów typu 'bajo', 'narazie', 'ty już tu nie grasz'. W powodzie musi być podane dokładne wytłumaczenie, za co gracz dostał bana.
    Gracze zbanowani mają do wyboru: odczekać okres bana i grać dalej, lub napisać na forum apelację - prośbę o odbanowanie.
    Każda osoba banująca ma obowiązek przeglądać dział apelacji http://adres-forum.pl i wypowiadać się w wątkach ze swoimi banami.
    Bany bedą zdejmowane tylko po akceptacji osoby banującej, wyjątki stanowią błahe powody banów i jasne przyznania się do winy i deklaracja poprawy.
    Proszę nie nakładać banów czy też innych kar na jakiś 'nieokreślony' xx czas jak to się często zdarza /baj(/ban) [id] [99999] [powód]. Ban nadany przez członków supportu nie może być dłuższy niż 30 dni. W przypadku złożenia przez poszkodowanego prośby o UB, administracja zadecyduje czy dany ban powinien zostać przedłużony.


## Uśmiercanie postaci:

**/ck** <id/nick> <powod> - uśmierca gracza. Powód musi być podany i musi odzwierciedlać faktyczny powód śmierci postaci np. "Wykrwawiła się na śmierć.". Powody bedą później możliwe do przeglądniecia na naszych stronach, więc niedopuszczalne jest podawanie powodów typu "ssij".

Przykładowe użycie:

_**/ck Elena Wykrwawiła się na śmierć**_

# Efekty:
- powód jest widoczny dla graczy w pobliżu umierającej osoby (/do)
- powód jest rejestrowany i prezentowany później przy postaci

**Zabronione jest dawanie byle jakich, obraźliwych bądź prostackich powodów, typu 'ssij', 'za noobstwo'. Jeśli ktoś da taki powód CK, to na pewno wyciągniemy wobec niego konsekwencje.**

Pamiętajcie również, że nie możecie nadużywać tej komendy. CK może być używane tylko w ostateczności i gdy nie ma innego wyjścia. Ta komenda nie może być zastępstwem na /warn, lub AJ.

Każda postać, która chce zostać uśmiercona musi przed CK odegrać akcję zgonu, śmierci przy nas. Kiedy dostrzeżemy nierealny powód, bądź małowiarygodnie gracz rozegra z nami akcję, nie możemy pozwolić uśmiercenie.

CK **nie będzie** nigdy anulowane - nie ma możliwości zmartwychwstania. Nie chcemy więc słyszeć nigdy skarg typu 'wbił mi CK bo miałem z nim na pieńku', gdzie jest choć cień wątpliwości że tak faktycznie było.


## Nadawanie punktów GP:

**/nadajgp**
Po jej wpisaniu ukazuje się okno, w który należy wybrać gracza, wprowadzić powód oraz wybrać ilość punktów GP: 1-20.



Obecne limity ilości nadawanych punktów GP:
- gracz może dostać punkty GP nie częściej niż raz na 30 minut.
- każdy supporter/administrator może nadać maksymalnie 20 punktów na 24 godziny

Limity te zostały dobrane na oko i najprawdopodobniej bedą zmieniane.

Ważne! Musicie dołożyć szczególnej staranności przy wprowadzaniu opisu nadania punktów GP. Niedopuszczalne jest stosowanie powodów typu "za akcję", "dobrze grasz" itd. Powód musi opisywać za co dokładnie gracz dostał punkty, a także motywować go oraz innych graczy do dalszego zdobywania punktów.

Lista nadanych punktów GP będzie publiczna, każdy będzie mógł ją przeglądać.

Limit 20 punktów/24h nie jest liczony z dokładnościa co do doby, tylko co do minuty. Oznacza to, że jeśli w tym momencie wydasz 20GP, to następne punkty będziesz mógł/a wydać dopiero za równo 24 godziny. Dlatego też najlepiej nie wydawać wszystkich punktów tylko dawać je małymi partiami.

Pamiętajcie też, że punkty GP to ma być nagroda dla graczy, przyznawana za naprawdę dobrą grę. Nie szastajcie nimi na lewo i prawo, gdyż wtedy znacznie stracą na wartości!


## Teleporty:

/wm1 ;
/wm2 ;
/wm3 ;  - teleporty do warsztatów, w celach wyłapywania napraw ooc, bądź bez DUTY.
/wm4 ;
/wm5 ; 


/tosk1 - Ośrodek Szkolenia Kierowców 1

/tum - Urząd Miasta

/tlspd - Departament Policji

/tsad - Sąd Rejonowy

/tlsn - Los Santos News

/tktitanic - Komis Titanic

/tkosc - Kościół na plaży

/tkurier - firma kurierska

/tsp - Straż Pożarna

/tbank - Bank

/tprze - Przechowalnia pojazdów

/tscena - Scena na plaży

/tpoczta - Poczta

/tpball - hala do Paintball'a

/twiez - kolonia karna

/tpigp - Pig Pen

/tgrapes - Grape Street

/tlcoli - Las Colinas

/tsilgan - Siłownia Ganton

/tdblock - Dead Blocks

/tkasyno - Kasyno obok urzędu

/tsm - Służby Miejskie

/twieza - najwyższy budynek w Los Santos (do stosowania CK)

/tss - Służby Specjalne
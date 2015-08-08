#Zaczynamy
Za chwilę poznasz co znajduje się na płytce. Jak ją podłączyć oraz jak uruchomić swój pierwszy program. Potem przejdziesz do bardziej zaawansowanych zagadnień. Baw się dobrze z ESP2866 i płytkami [FUNPAM](http://www.pamjgora.pl/sklep/index.php/produkt/plytka-startowa-do-modulu-esp8266-012)!

##Co na płytce
###Opis złącz
Złącze   | Przeznaczenie
-------- | -------------
JP1      | Podłączone do portu GPIO00. Zwarte pozwala przejść w tryb wgrywania firmware
JP2      | Podłączone do portu GPIO02. Dedykowane pod magistralę 1Wire
JP3      | UART. Port Szeregowy toleruje napięcia +5V i +3,3V. Rozstaw nóżek zgodny z modułem FTDI232.
JP4, JP5 | Podłączone bezpośrednio do UART modułu ESP2866. Akceptuje tylko napięcia +3.3V
JP6      | Porty GPIO, poziomy logiczne +5V
JP7      | Porty GPIO, poziomy logiczne +3.3V
JP8      | Podłączony do GPIO04. Przeznaczony do podłączenia przycisku, przełącznika itp.
JP9      | Port analogowo cyfrowy

###Zasilanie
Płytka jest zasilania przez standardowe złącze microUSB. Napięciem +5V. Sam moduł ESP jest zasilany stabilizowanym napięciem +3,3V. 

###Porty wej/wyj (GPIO)
Porty modułu ESP2866 są wyprowadzone na złącza GPIO w wersji 5V (złącze JP6) oraz w wersji 3,3V (złącze JP7). 

Numeracje złącz liczymy od lewej do prawej, w rzędach.

Złącze JP6 GPIO +5V | Przeznaczenie
---------- | -------------
1          | GPIO14
2          | GPIO12
3          | GPIO13
4          | GPIO04
5          | GPIO05
6          | GPIO00
7-12       | GND

Złącze JP6 GPIO +3.3V | Przeznaczenie
---------- | -------------
1          | GND
2          | GND
3          | GPIO14
4          | GPIO12
5          | GPIO13
6          | GPIO04
7          | GPIO05
6          | GPIO00


Port GPIO2 ma osobne złącze (JP2) przeznaczone do podłączenia urządzeń na magistrali 1WIRE. 

Przy wgrywaniu nowego firmware, do modułu ESP2866, trzeba podać na port GPIO0 niski poziom. Do tego przewidziano złącze JP1. Przy zwartym złączu, po restarcie, będzie można załadować nowy firmware. 

Złącze JP8 jest podłączone do portu GPIO04. Jest dodane aby łatwo podłączyć przycisk sterujący.

###Komunikacja z UART
Złącze JP3 służy do bezpośredniej komunikacji szeregowej z modułem ESP. Rozstaw nóżek odpowiada popularnemu konwerterowi USB/RS: FTDI232. Płytka konwertuje napięcia na złączu szeregowym do 3.3V, więc można bez obaw podłączać sygnały o napięciu 5V.

![FTDI232](https://cloud.githubusercontent.com/assets/13647476/9151709/aedfebfe-3e0c-11e5-8f63-59ffa0db35d1.png)

##Załadowanie nowego firmware (opcja)
Moduły ESP2866 mogą mieć zainstalowany różny firmware. Nie jest wymagana jakaś specjalna wersja aby używać płytki w swoich projektach. Jeżeli jednak chcesz skorzystać ze źródeł programów z tej strony, proponujemy zainstalować przygotowany firmware. Programy były testowane właśnie na nim. Możesz także sam przygotować swój firmware. 

* Ściągnij program do ładowania firmware z [tej strony](https://github.com/nodemcu/nodemcu-flasher/raw/master/Win64/Release/ESP8266Flasher.exe).
* [Pobierz firmware](https://github.com/funpam/esp/raw/master/firmware/nodemcu-master-9-modules-2015-07-11-20-51-48-float.bin).
* Podłącz konwerter USB/UART do złącza JP3. Jeden ze skrajnych pinów konwertera to GND, znajdź GND na złączu JP3 i prawidłowo zamocuj kownerter w złączu JP3. 
* Podłacz konwerterm kablem USB do komputera.
* Zewrzyj złącze JP1.
* Podłącz zasilanie do płytki. Zielona dioda +3.3V na płytce powinna się zaświecić.
* Uruchom program do ładownia firmware.

![firmware loader](https://cloud.githubusercontent.com/assets/13647476/9151815/b8b0f6fa-3e11-11e5-9155-ad99ed31d1de.png)

* Wejdź do zakładki 'Config', wybierz wcześniej ściągnięty firmware klikając na ikonkę koła zębatego (w drugiej linii). Zaznacz checkbox po lewej stronie (jak na obrazku poniżej).

![screenshot 519](https://cloud.githubusercontent.com/assets/13647476/9151839/da4b8ea0-3e12-11e5-8b29-10be5442904b.png)

* Ponownie przejdź do zakładki 'Opertation' i naciśnij przycisk 'Flash'. Najpierw program rozpozna moduł ESP. a potem zacznie ładować program. 

![screenshot 522](https://cloud.githubusercontent.com/assets/13647476/9151861/ed396fc2-3e13-11e5-8841-2c18aaf095b6.png)

Jeżeli nic się nie dzieje (w polu AP MAC nie ma adresu MAC) odłącz na chwilę zasilanie. I podłącz ponownie. 
Po ok. minucie firmware powinien się wgrać. 

![screenshot 523](https://cloud.githubusercontent.com/assets/13647476/9151881/7f4c163a-3e14-11e5-8665-f547b40e3bd3.png)

* Odłącz zasilanie i rozewrzyj złącze JP1.
* Podłącz ponownie zasilanie. Płytka jest gotowa do pracy.

##Podłączenie płytki

* Zainstaluj na komputerze program do komunikacji z modułami ESP2866. Dalsze kroki będą pokazane na przykładzie programu LuaLoader
* Podłącz konwerter USB/UART do złącza JP3. Płytka była testowana z konwerterem: FTDI232. Złącze miniUSB konwertera podłącz do komputera
* Uruchom program LuaLoader, wybierz odpowiedni port szeregowy i naciśnij connect.
* Podłącz zasilanie (z portu USB/zewnętrznego zasilacza) do portu microUSB na płytce.
* Powinieneś zobaczyć jakieś znaczki na konsoli w programie (w zależności od wersji firmware zainstalowanym na module ESP2866).
* 


##Ładowanie programu
Proces ładowania programu pokażemy na przykładzie programu [LuaLoader](http://benlo.com/esp8266/) to ściągnięcia [z tej strony](http://benlo.com/esp8266/LuaLoader.zip)

* Upewnij się że konwerter jest podłączony, płytka jest zasilana, złącze JP1 jest rozwarte.
* Uruchom program LuaLoader

![screenshot 524](https://cloud.githubusercontent.com/assets/13647476/9151919/c2311080-3e15-11e5-9c50-e4a7743db559.png)

* Jeżeli uruchamiasz program pierwszy raz, skonfiguruj prawidłowo port szeregowy na którym pracuje konwerter. W menu 'Settings' wybierz 'Serial Advanced Settings' i tam wybierz odpowiedni port. Reszty parametrów nie musisz ustawiać.
* Wybierz program który chcesz załadować wciskając przycisk Upload File...
* Uruchom program wciskając przycisk dofile.

Jeżeli na płytce pracował jakiś program, należy wcześniej zrestartować moduł (przycisk Restart).
Jeżeli używasz naszej wersji init.lua po restarcie zatrzymaj liczniki (przycisk tmr.stop). 

##Automatyczne uruchamianie programu
Jeżeli chcesz aby Twój program został załadowany po restarcie modułu, nazwij go init.lua.
Możesz także skorzystać z gotowego programu init.lua. 

*Załaduj wcześniej swój program (ale go nie uruchamiaj). 
*Zmień w pliku init.lua nazwę programu który należy uruchomić.

#Projekty
##Pomiar temperatury
Już niebawem
##Zdalna konfiguracja parametrów WIFI modułu ESP
Już niebawem
##Przesyłanie danych telemetrycznych
Już niebawem
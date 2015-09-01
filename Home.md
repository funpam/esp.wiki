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
Moduły ESP2866 w zależności od dostawcy mogą mieć zainstalowany różny firmware. Nie jest wymagana jakaś specjalna wersja aby używać płytki funpam w swoich projektach. Jeżeli jednak chcesz skorzystać ze źródeł programów z tej strony, proponujemy zainstalować przygotowany firmware. Programy były testowane właśnie na nim.

* Ściągnij program do ładowania firmware z [tej strony](https://github.com/nodemcu/nodemcu-flasher/raw/master/Win64/Release/ESP8266Flasher.exe).
* [Pobierz firmware](https://github.com/funpam/esp/raw/master/firmware/nodemcu-master-9-modules-2015-07-11-20-51-48-float.bin).
* Podłącz konwerter USB/UART do złącza JP3. Jeden ze skrajnych pinów konwertera to GND, znajdź GND na złączu JP3 i prawidłowo zamocuj kownerter w złączu JP3. 
* Podłącz konwerter kablem USB do komputera.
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

##Podłączenie płytki i załadowanie programu
Proces ładowania programu pokażemy na przykładzie programu [LuaLoader](http://benlo.com/esp8266/) to ściągnięcia [z tej strony](http://benlo.com/esp8266/LuaLoader.zip)

* Upewnij się że konwerter jest podłączony do złącza JP3 , płytka jest zasilana, złącze JP1 jest rozwarte. Port szeregowy od konwertera USB/UART nie jest używany przez inny program (np. firmware loader).
* Uruchom program LuaLoader

![screenshot 525](https://cloud.githubusercontent.com/assets/13647476/9152194/c66d5358-3e1e-11e5-9ad7-89d60b2e760d.png)

* Jeżeli uruchamiasz program pierwszy raz, skonfiguruj prawidłowo port szeregowy na którym pracuje konwerter. W menu 'Settings' wybierz 'Serial Advanced Settings' i tam wybierz odpowiedni port. Reszty parametrów nie musisz ustawiać.
* Podłącz program LuaLoader do portu szeregowego (wybierz z menu opcję 'Connect')
* Wybierz program który chcesz załadować wciskając przycisk Upload File...
* Uruchom program wciskając przycisk dofile. 

Przetestuj procedurę przedstawioną powyżej, wgrywając plik [blinkLed.lua](https://github.com/funpam/esp/raw/master/software/LUA/init_and_setup/blinkLed.lua). Zapala on cyklicznie diodę LED2 na płytce.

Jeżeli wcześniej był uruchomiony jakiś program, należy zrestartować moduł (przycisk Restart w LuaLoaderze).
Jeżeli używasz naszej wersji init.lua, po restarcie zatrzymaj liczniki (przycisk tmr.stop). 

##Automatyczne uruchamianie programu
Jeżeli chcesz aby Twój program został załadowany po restarcie modułu, nazwij go init.lua.
Możesz także skorzystać z gotowego programu init.lua dostępnego w naszym repozytorium.

* Załaduj wcześniej swój program (ale go nie uruchamiaj). 
* Zmień w pliku init.lua nazwę programu który należy uruchomić.

#Projekty
##Podstawowa konfiguracja modułu WIFI
Sposobów konfiguracji modułu ESP2866 jest wiele. Najprostszy to skonfigurowanie parametrów w samym programie LuaLoader:

![screenshot 526](https://cloud.githubusercontent.com/assets/13647476/9152198/fe454dda-3e1e-11e5-9e29-7fee81ace088.png)

Przygotowaliśmy dla Ciebie bardziej uniwersalne rozwiązanie. Po restarcie modułu, dobrze by było aby program który napisałeś, automatycznie się uruchomił. Wystarczy nazwać go 'init.lua'. Problem pojawia się gdy program ma błędy i moduł sam się restartuje. Ciężko jest wtedy wyjść z takiej pętli. Przygotowaliśmy dla Ciebie wersję init.lua dzięki której będziesz mógł skonfigurować parametry WIFI oraz w wygodny sposób zatrzymasz moduł po restarcie. Program umożliwia też przejście w tryb konfiguracji przez WWW, ale o tym w kolejnej sekcji... 

Poniżej procedura jak załadować taki plik init.lua:

* ściągnij z repozytorium plik [init.lua](https://github.com/funpam/esp/raw/master/software/LUA/init_and_setup/init.lua) oraz [createConfFile.lua](https://github.com/funpam/esp/raw/master/software/LUA/init_and_setup/createConfFile.lua) oraz [blinkLed.lua](https://github.com/funpam/esp/raw/master/software/LUA/init_and_setup/blinkLed.lua)
* dowolnym edytorem tekstowym (np. [notepad++](https://notepad-plus-plus.org/download/)) zmień linie 9 i 10 w pliku createConfFile.lua, podając nazwę sieci WIFI i hasło.

```LUA
file.writeline("ssidName") -- wifi ssid name
file.writeline("wifi_password") -- wifi password
```
* wgraj 3 wymienione wyżej programy do modułu ESP (jak to zrobić opisano [parę linijek wyżej](https://github.com/funpam/esp/wiki#pod%C5%82%C4%85czenie-p%C5%82ytki-i-za%C5%82adowanie-programu)).
Powinieneś zobaczyć logi podobne to tych poniżej:

```
Binary upload: C:\createConfFile.lua
> >>>>>> 
584 bytes uploaded to createConfFile.lua
> = node.heap()
15264
> uart.setup(0,9600,8,0,1,0)
> > > 
9 sierpień 2015  18:37:24
Binary upload: C:\init.lua
> >>>>>>>>>>>>> 
1400 bytes uploaded to init.lua
> = node.heap()
15336
> uart.setup(0,9600,8,0,1,0)
> > > 
9 sierpień 2015  18:37:49
Binary upload: C:\blinkLed.lua
> >>>>>>>> 
756 bytes uploaded to blinkLed.lua
> = node.heap()
15400
```

* uruchom raz program createConfFile.lua (komenda 'dofile'). Ten prosty programik stworzy plik tekstowy (conf.txt) z nazwą sieci WIFI i hasłem (otwartym tekstem!) Jeżeli jesteś bardzo wrażliwy na bezpieczeństwo swojej sieci, stwórz dedykowaną sieć WIFI pod moduły ESP). 

* upewnij się że złącze JP8 nie jest zwarte. Zrestartuj moduł (button 'Restart' w programie LuaLoader lub wyłącz na chwilę zasilanie). Po restarcie automatycznie wgra się plik init.lua, odczyta dane z pliku (conf.txt), połączy się z siecią WIFI oraz uruchomi program blinkLed.lua, który cyklicznie zapala diodę LED2 na płytce funpam.

* po restarcie zobaczysz czy program prawidłowo namierzył Twoją sieć i udało mu się podłączyć (zacznie cyklicznie świecić dioda LED2 na płytce)

##Konfiguracja parametrów WIFI modułu ESP przez stronę WWW

Moduł ESP2866 można łatwo podłączyć do lokalnej sieci WIFI. Trzeba jednak jakoś podać nazwę sieci i hasło dostępu. Najszybciej można zapisać dane bezpośrednio w kodzie programu. Poniżej zaprezentujemy alternatywne podejście. Za pomocą zwarcia zworki JP8 można uruchomić program init.lua w tryb konfiguracyjny. Wywoła on program setup.lua, w którym uruchomimy tymczasową sieć WIFI (moduł ESP2866 będzie pracował jako Access Point) oraz zestawimy serwer WWW z prostą stroną do konfiguracji docelowej sieci WIFI.
Poniżej procedura jak to zrobić:
* Przegraj program [init.lua](https://github.com/funpam/esp/raw/master/software/LUA/init_and_setup/init.lua) (jeżeli go jeszcze nie masz)
* Przegraj program [setup.lua](https://github.com/funpam/esp/raw/master/software/LUA/init_and_setup/setup.lua) na płytkę.
* Zewrzyj zworkę JP8 na płytce FUNPAM
* Zrestartuj moduł ESP (np. wyłącz na chwilę zasilanie)
* Wyszukaj na komputerze sieci WIFI o nazwie: ESP_ciagcyfr   
![screenshot 539](https://cloud.githubusercontent.com/assets/13647476/9542600/7d528d6a-4d72-11e5-9e70-4f855a73e895.png)
* Podłącz się do tej sieci. Standardowe hasło to: "1234567890", (możesz je zmienić modyfikując kod setup.lua)
* Podłącz się przeglądarką www pod adres: http://192.168.4.1
* Wpisz nazwę i hasło sieci WIFI do której moduł ESP2866 będzie się starał połączyć po restarcie
* Zapisz zmiany
![screenshot 540](https://cloud.githubusercontent.com/assets/13647476/9542725/a8e8f44a-4d73-11e5-8a29-051aba2c53ae.png)

* Rozewrzyj złącze JP08
* Zrestartuj moduł

Program setup.lua zapisał dane do sieci w pliku tekstowym na module ESP. Po restarcie program init.lua odczyta je i będzie próbował się połączyć do sieci WIFI. Na konsoli prawidłowe komunikaty wyglądają tak:

![screenshot 541](https://cloud.githubusercontent.com/assets/13647476/9542759/1106e55a-4d74-11e5-837f-0fc2238f22e7.png)

Jeżeli widzisz powtarzający się wielokrotnie komunikat: IP unavaiable, Waiting... to coś poszło nie tak.
Wejdź jeszcze raz w tryb konfiguracji (JP8 zwarta) sprawdź czy dobrze wpisałeś nazwę sieci i hasło). Ta metoda zakłada również, że docelowy router WIFI ma włączony serwer DHCP (dynamiczne przydzielanie adresów IP).

##Pomiar temperatury
Do pomiaru temperatury wykorzystamy popularny układ DS18B20:

![sensor_ds18b20](https://cloud.githubusercontent.com/assets/13647476/9552055/7faefdda-4db5-11e5-8e75-09937cdc071f.jpg)

Uruchomimy także serwer www z aktualną temperaturą.
Procedura:
* Przegraj do modułu ESP2866 trzy pliki: [ds18b20.lua](https://github.com/funpam/esp/raw/master/software/LUA/temperature/ds18b20.lua), [temp_via_web.lua](https://github.com/funpam/esp/raw/master/software/LUA/temperature/temp_via_web.lua), [init.lua](https://github.com/funpam/esp/raw/master/software/LUA/temperature/init.lua)

* Programy mogą być także uruchamiane w postaci skompilowanej (zabierają wtedy mniej zasobów). Biblioteka do obsługi ds18B20 jest zasobożerna, dlatego należy ją wcześniej skompilować. W oknie programu lualoader wybierz program ds18b20.lua i wciśnij przycisk "compile". Jak na screenie poniżej: 

![screenshot 543](https://cloud.githubusercontent.com/assets/13647476/9552214/a995a54e-4db6-11e5-89ae-fdd4b01425f5.png) 

* Podłącz układ DS18B20 do złącza JP2 na płytce FUNPAM: Popatrz na napisy na układzie DS18B20. Pierwsza nóżkę z lewej stroyn podłącz do pinu GND na JP2, środkową do pinu 1-Wire, prawą do pinu +3,3V

* Zrestartuj moduł (wyłącz na chwilę zasilanie)

Obserwuj konsolę, jeżeli prawidłowo skonfigurowałeś sieć WIFI to program init.lua podłaczy się do Twojej lokalnej sieci. Zobaczysz również link który należy uruchomić w przeglądarce www:
"Open this url to read temperature  http://adres.ip.nadany.espkowi"

![screenshot 544](https://cloud.githubusercontent.com/assets/13647476/9552353/ac010b10-4db7-11e5-943b-eb96fb41b178.png)

Na otwartej stronie pojawi się odczytana temperatura:

![screenshot 542](https://cloud.githubusercontent.com/assets/13647476/9552401/041711fa-4db8-11e5-9e7e-818f3355efb4.png)

Właśnie odczytałeś temperaturę przez WWW!

##Przesyłanie danych telemetrycznych
Coś naprawdę ciekawego. Bez większych nakładów  za pomocą karty [FUNPAM] i serwisu https://thingspeak.com/ można zbierać dane np. o temperaturze. Poniżej procedura:

* Pierwszym krokiem jest stworzenie sobie konta na https://thingspeak.com/users/sign_up Proces ten jest standardowy. 
* Następnym etapem jest stworzenie kanału gdzie będzie można rejestrować dane. Z menu Channels, wybieramy My Channels a tam wybieramy: New Channel

![screenshot 545](https://cloud.githubusercontent.com/assets/13647476/9614802/523a6c6c-50f4-11e5-8034-1303f0caeb6d.png)

W każdym kanale (channel) można gromadzić dane z maksymalnie 8 źródeł. 
![screenshot 546](https://cloud.githubusercontent.com/assets/13647476/9614931/391e132c-50f5-11e5-8360-36b54de000c9.png)

* Aby można było dane poprawnie przesłać, należy znać tzw API KEY. Po stworzeniu kanału, można go odczytać wchodząc w dany kanał i w zakładkę API Keys:

![screenshot 547](https://cloud.githubusercontent.com/assets/13647476/9615002/beb023cc-50f5-11e5-968c-4619ec69f929.png)

Trzeba skopiować string z pola "key" aby dodać go potem w kodzie programu.

* Podłączyć czujnik temperatury (dallas DS18B20) do płytki FUNPAM jak w poprzednim przykładzie.

* Skopiować na lokalny dysk program: [thingspeak_temperature.lua](https://github.com/funpam/esp/raw/master/software/LUA/thingspeak/thingspeak_temperature.lua) i wpisać prawidłowy API KEY do zapisu (jak go zdobyć opisano wyżej)

```LUA
thingspeakKey="XE8TZ74P34CXQKCZ" --put here your thinkspeak.com key 
```

* Przegrać na kartę FUNPAM programy: [init.lua](https://github.com/funpam/esp/raw/master/software/LUA/thingspeak/init.lua) oraz program: thingspeak_temperature.lua ze zaktualizowanym API KEY.

* Zrestartować moduł ESP2866.

Niektóre wersje czujnika DS18B20 źle podawały temperaturę przy pierwszym pomiarze, dlatego w programie [thingspeak_temperature.lua](https://github.com/funpam/esp/raw/master/software/LUA/thingspeak/thingspeak_temperature.lua) ignorowany jest pierwszy odczyt temperatury.

Zbierane dane można oglądać bezpośrednio na stronie kanału np: https://thingspeak.com/channels/33997

![screenshot 548](https://cloud.githubusercontent.com/assets/13647476/9615597/7e10a19e-50f9-11e5-87be-3c33577ab598.png)

Jest też dostępne API oraz rozszerzenia https://thingspeak.com/apps pozwalające wykorzystać zebrane dane w bardziej zaawansowany sposób.


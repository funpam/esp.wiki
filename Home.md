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

##Podłączenie płytki
##Ładowanie firmware
##Załadowanie programu
#Projekty
##Pomiar temperatury
##Zdalna konfiguracja parametrów WIFI modułu ESP
##Przesyłanie danych telemetrycznych do internetu
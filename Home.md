#Zaczynamy
##Co na płytce
###Zasilanie
Płytka jest zasilania przez standardowe złącze microUSB. Moduł ESP jest zasilany stabilizowanym napięciem +3,3V. Każdy port modułu ESP2866 jest wyprowadzony na złącza GPIO w wersji 5V (złącze JP6) oraz w wersji 3,3V (złącze JP7). 
###Porty wej/wyj (GPIO)
Dodatkowo port GPIO2 ma osobne złącze (JP2) przeznaczone do podłączenia urządzeń na magistrali 1WIRE. 
Przy wgrywaniu nowego firmware trzeba podać na port GPIO0 niski poziom. Do tego przewidziano złącze JP1. Złącze JP8 jest podłączone do portu GPIO04 dodane aby łatwo podłączyć przycisk sterujący.
###Komunikacja z UART
Złącze JP3 służy do bezpośredniej komunikacji szeregowej z modułem ESP. Rozstaw nóżek odpowiada popularnemu konwerterowi USB/RS: FTDI232. Płytka konwertuje napięcia na złączu szeregowym do 3.3V, więc można bez obaw podłączać sygnały o napięciu 5V.

###Opis złącz
Złącze | Przeznaczenie
------ | -------------
JP1 | Content cell 2
JP2 | Content column 2
JP3 | Content column 2
JP4, JP5 | Content column 2
JP2 | Content column 2
JP2 | Content column 2
JP2 | Content column 2
JP2 | Content column 2


##Podłączenie płytki
##Ładowanie firmware
##Załadowanie programu
#Projekty
##Pomiar temperatury
##Zdalna konfiguracja parametrów WIFI modułu ESP
##Przesyłanie danych telemetrycznych do internetu
# Programmēšana - pamatkurss
Autors: **Felicita Meijere**
## Kā palaist

- atvērt programmas atrašanās vietu;
- palaist.

## Licence
MIT nosaka, ka veicot kaut ko ar manu kodu, jānorāda **mani** kā sākotnējo autoru.

## MIT un GPL prasības
MIT - "License and copyright notice" - licencētajam materiālam jāpievieno licences un autortiesību paziņojuma kopija.
GPL - kopā 4. viena no tām ir tā pati "License and copyright notice", cita - "Disclose source", Izplatot licencēto materiālu, ir jābūt pieejamam avota kodam.

## Kāpēc MIT
MIT licence ir mazāk ierobežojoša, jo tā ļauj citiem brīvi izmantot manu programmu. Tā neprasa atklāt modificētā projekta sākotnējo kodu, atšķirībā no GPL, kas noteiktos gadījumos pieprasa atvasinātā darba sākuma kodu izplatīt ar tādu pašu licenci.

## Piezīmes

### 2.1 uzdevumi

 1.uzd
a =  'str'
b = 'int'
c =  'float'

 3.uzd
"ValueError" rādās pie 'Int' rindas, 11
ievadod "1,5" nevis "1.5", jo python skaitli atdalītu ar komatu neuztver kā skaitli.
Python decimālskaitļi jāraksta ar punktu, jo komatam ir cita funkcija, ko tas veic.

### 2.2 uzdevumi

1.uzd
tiek izdrukāts "55"
ieliekot int(), tiek izdrukāts "10"
bojājums atkarībā no HP vērtības:
0 = 0.0
-50 = -60  - matemātiski ir pareizs, bet pēc lōģikas, Anna jau mirusi..
tukšs = ValueError

Palaižot ar jaudu "abc" rādās ValueError
pirmā ievade bīstamāka, jo tur ir sarkana krāsa.

### 2.3 uzdevumi

1.uzd.
print(17 / 5) = 3.4
print(17 // 5) = 3
print(17 % 5) = 2

print(2 ** 3) = 8

3.uzd.
:.1f figūriekavās noapaļo bezgalīgo decimālskaitli līdz desmitdaļām.

### 2.4 uzdevumi

3.uzd.
labs mainīgā vārds ir svarīgāks par komentāru, jo labāk ir uzreiz uzrakstīt/izskaidrot kaut ko skaidri, nevis lieki rakstīt papildus komentārus, atkārtojot to, kas jau it kā uzrakstīts.

### 3.1 Zarošanās

1.uzd
6. - rakstot (5 = 5) rādās SyntaxError, jo = piešķir vērtību, bet == salīdzina

3.uzd.
 1. izvade "Tu esi pilngadīgs."
 2. izvade "Tu vēl esi nepilngadīgs."
 3. izvade "Lūdzu ievadi skaitli no 1 līdz 99+." (Kļūda)
7. jāpārbauda atsevišķi, lai pārliecinātos, vai funkcija vai nosacījums konkrētajā punktā vispār pastāv un vai tajā nemainās uzvedība.

papilduzd.
if/elif secība ir svarīga, jo elif ir "citādi ja" - sākumā jānosaka "ja", tikai tad var meklēt, kas notiek, ja nav "ja".
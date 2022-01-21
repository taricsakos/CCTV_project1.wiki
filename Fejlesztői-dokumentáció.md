# A projekt leírása

## Projektünk egy otthoni biztonsági kamerát mutat be, melyet kétféle módban lehet használni: 

1. Egy arcfelismerésre alkalmas biztonsági kamera, melyet célszerű a ház bejáratán kívülre felszerelni, ezzel megtekinthető, hogy csengetéskor / kopogtatáskor egy általunk ismert, vagy nem ismert személy tartózkodik épp az ajtó előtt.
2. Mozgásérzékelővel ellátott biztonsági mód, mely mozgás érzékelésekor elindítja a kamerát és felveszi a mozgás pillanatától számított 20 másodpercet, melyet aztán a megadott email címre el is küld.

***

# Felhasznált elemek

* _Raspberry Pi 4 (4 GB)_
* _16 GB memóriakártya_
* _A189 PIR mozgásérzékelő szenzor_
* _Raspberry Pi Camera Board v2 - 8MP_
* _55x85, 400 pontos próbapanel_ 
* _A1953 jumper kábel 75mm-es (Female-Male)_

***

# Tervezés

Tervezéskor a legégetőbb kérdés a kamera házának felépítése volt, ugyanis nem volt hűtőborda, sem ventilátor a készletben, viszont szükség volt a kábel menedzselések miatt a belső helyre, így egy régi telefon dobozból készült el, mely be lett tekerve fa hatású szalaggal. A szellőzés oly módon lett megoldva, hogy lyukakat fúrtunk a "ház" tetejére amin keresztül beáramlik a levegő. A kamera és mozgásérzékelő szenzor is, valamint a többi szükséges port is megkapták a saját bemetszésüket a ház oldalába.

## Áramköri rajz

![Áramkör](https://github.com/taricsakos/CCTV_project1/blob/main/images/aramkor.PNG)

Mind a PIR szenzor mind a Pi rendelkezik egy-egy DC power (piros) és Ground (fekete) pin-el amik az ábrán látható módon lettek bekötve. Továbbá a PIR-nek a szenzorát vezérlő kábel (narancssárga) a Pi-nek egy gpio pin-jével lett összekötve. A kamera a Pi egyedi kamera port-jába lett bekötve.

## A projekt működése folyamatábrával

### Mozgásérzékelés

![Mozgásérzékelő biztonsági felvétellel](https://github.com/taricsakos/CCTV_project1/blob/main/images/chart_1.PNG)

A mozgásérzékelő folyamatábrájában látható a működés, és a parancsok végrehajtási sorrendje. A szenzor elsőként a mozgást keresi a kamera látószögében, ha érzékelte a mozgást a kamera felvétel funkcióját beindítja, ami egy megadott időtartamú felvételt készít amin ezután formátumkonverziót hajt végre és elküldi email-ben a kész anyagot, és végül ezt a felvételt törli a Pi memóriájából, hogy ne foglaljon helyet a full hd (1920 x 1080) mérete miatt.


***

### Élő felvétel képe és a kamera mozgatása

![Élő felvétel és forgómotor irányítás](https://github.com/taricsakos/CCTV_project1/blob/main/images/chart_2.PNG)

A kamera képe a program futásakor egy Flask-server segítségével a megadott porton elérhetővé válik. Az oldal megnyitásakor elérhetővé válnak a forgómotort vezérlő gombok a képernyő alján, melyek lenyomásakor a kamera megadott fokot fordul adott irányba. A képernyő bal alsó sarkában van egy ki/be kapcsoló gomb is.
A kamera ezen felül végig figyel és keresi az arcokat. Ha talál egyet, akkor scanneli és ezután 2 lehetséges kimenet van. Az első, hogy az arcot már korábbról ismerte / előre be volt táplálva a rendszerbe és ekkor az illető nevét is kiírja, a másik lehetőség, hogy a személy ismeretlen a számára, ilyenkor az illető neve helyett az "Unknown" felirat jelenik meg a képernyőn.


***

# Felmerülő problémák

Sajnos az eredeti elképzelést nem sikerült 100%-ban megvalósítani, ugyanis az ötlet az volt, hogy a kamera 1. funkciójában kap még egy extra motort a ház aljára, melyet majd egy okos eszközről / laptopról / egyéb kijelzőkről lehetett volna forgatni jobb-bal irányba. Tekintettel, hogy a tervezés pillanatában nagy hiány volt a félvezetőkből, néhány alkatrészre többet kellett várni a megérkezésre, valamint anyagilag is próbáltunk egy bizonyos határt nem átlépni, ugyanis némely alkatrész horribilis árakon szerezhető csak be.
Legsajnálatosabb probléma, hogy a Pi folyamatos melegedése és hűtésének nem megoldhatósága a hát kialakítása miatt a forgómotor nem került implementálásra, így sajnos fizikailag nem tudtuk megvalósítani, de a kódolást meghagytuk a látszat kedvéért. Ennek nyomait majd egy későbbi pontban láthatjuk.

***

# Hardver specifikáció

Tekintettel arra, hogy milyen kis rendszerről van szó, a Pi 4-es verzió már elég erős gépezetnek számít.
### Műszaki jellemzői:
* _CPU: Broadcom BCM2711, quad-core ARM Cortex-A72 (ARM v8) 64bit SoC @ 1.5GHz_
* _RAM: 4GB LPDDR4-3200 SDRAM_
* _GPU: VideoCore VI graphics, H.265 (4kp60) & H.264 (1080p60) decode, H264 (1080p30) encode, OpenGL ES 1.1, 2.0, 3.0 graphics_
* _LAN: True Gigabit Ethernet_
* _Wifi: 802.11b/g/n/ac szabvány 2.4GHz és 5GHz_ 
* _BT: Bluetooth 5.0 & BLE_
* _USB: 2× USB 3.0 és 2× USB 2.0 portok__
* _HDMI: 2 × micro-HDMI ports (1 × 4kp60 or 2 × 4kp30)_
* _Tápellátás: USB-C csatlakozón 5V 3A-ig_
* _PoE képes (külön vásárolható PoE+ HAT segítségével)_
* _Üzemi hőmérséklet tartomány: 0-50°C között_

### Kamera jellemzői:
* _hátulról megvilágított Sony IMX219 modul_
* _fix fókusz_
* _1080p/30p videó_
* _3280x2464 állókép felbontás_
* _kiváló képminőség_
* _színhűség_
* _kevés fényben nyújtott jó teljesítmény_
* _Raspberry Pi Videocore IV GPU kompatibilis_
* _javított automata fehéregyensúly állítás (1800 és 16000K színhőmérséklet tartományban)_
* _150mm-es bekötő kábel_

### Mozgásérzékelő jellemzői:
* _7m-es érzékelési távolság_
* _120°-os látószög_
* _5-16V-os működési feszültség_
* _3,3V-os logikai kimenet_

A mozgásérzékelő szenzort továbbá kalibrálni kellett a tetején található 2 db kalibráló csavarral, az egyik a triggerelésért felel, vagyis, hogy milyen gyorsan történjen meg az érzékelést követő parancsok futása, ez az alap beállításon van, azaz LOW, vagyis azonnali. A másik pedig az érzékenységért felel, hogy a szenzor mekkora mozgástól érzékeljen, ezen módosítani kellett középértékhez, mert túlságosan is érzékelt minden apró mozdulatot (még akár a függöny mozgását is a szobában, amit a szél megmozdított). Ezek a csavarok az alábbi ábrán láthatók:

![Érzékenység és trigger időzítés](https://github.com/taricsakos/CCTV_project1/blob/main/images/PIR.PNG)

***

# Szoftver specifikáció

Az _[Raspberry](https://www.raspberrypi.com/software/)_ hivatalos oldaláról letölthető Imager segítségével a "Raspberry Pi OS (Legacy) with desktop" verziójú OS kerül telepítésre. Esetünkben elég volt a lite verzió, ugyanis csak néhány funkcióra volt szükségünk, nem szerettük volna, ha túl sok a szemét, amely helyet foglal és valószínűleg letiltásra kerülnek.
 
### További használt szoftverek:

* _Windows távoli asztal kapcsolat_
* _MobaXterm_
* _WinSCP_
* _Visual Studio Code_

***

# Kódolás

Vezérlő kódok lettek megírva, melyek bizonyos funkciókat irányítanak. Az első funkciót a _surveillance.py_ vezérli melyben kódon belül is találhatók leírások az egyes részekhez.

### A tesztelő kódok

Található egy _facerec_pi_test.py_ nevű fájl, melyet az arcfelismerés tesztelésére hoztunk létre, ennek a fő programban nincs beleszólása, csupán része volt az fejlesztésnek.
A _facerec_pi_test_profiles.py_ egy másik tesztelésre szolgált, ahol a rendszer kap egy ún. **mintát** amit az algoritmus megvizsgál, később ez alapján tudja beazonosítani a személyeket. **FIGYELEM** ez nem egy okos kamera, így nem tudja felismeri az adott személyt, ha az valamilyen formában kitakarja az arcának részeit pl.: sállal/maszkkal eltakart száj, napszemüveg viselet stb. Ez a kód már fontos szerepet játszik a funkció kódok működésénél. Működését tekintve abban különbözik az előbbitől, hogy itt már képes egyszerre több arcot is azonosítani, nem csak egyet-egyet vesz figyelembe.

***

A leírásban említett 1. funkciót ténylegesen vezérlő kódok a _camera.py_ , _main.py_ illetve a _servo.py_ . 
### camera.py 
Ez a kódsor a _facerec_pi_test_profiles.py_ -vel együtt működik, a már ismert arcokhoz egy keretet csatol, és a keret aljához a mintában megadott nevet csatolja. Előfordul, hogy egy már ismert archoz is az "Unknown" feliratot társítja, ilyenkor egy félrenézés majd vissza a kamerába mozdulat megoldhatja a  bugot. Sajnos az AI kissé tompa, mert teszteléskor is rengetegszer felismert minta alapján egy rossz személyt és onnantól nem volt hajlandó másként felismerni. A tényleges probléma gyökerét nem sikerült megtalálni, ez élesben is előfordulhat alkalmanként. 

### servo.py
Ez vezérelné a végül meg nem valósított forgómotort, a kamerát lehet fogatni vele jobbra-balra illetve centralizálni, ha szeretnénk a kamerát alap szögbe állítani.

### main.py
Végül a legfontosabb vezérlő, mely futtatáskor egy élő streamet nyit Flask segítségével, ahol a kamera képét élőben láthatjuk. A megnyitott oldalt a Pi IP címén keresztül érhetjük el, természetesen ugyan azon a hálózaton kell lennie a készülékünknek mint a Pi-nek (Pi IP cím + :5000). 

***

# Kész projektről készült képek

<img src="https://github.com/taricsakos/CCTV_project1/blob/main/images/projekt_1.PNG" width="200"/>
<img src="https://github.com/taricsakos/CCTV_project1/blob/main/images/projekt_2.PNG" width="200"/>
<img src="https://github.com/taricsakos/CCTV_project1/blob/main/images/projekt_3.PNG" width="200"/>
<img src="https://github.com/taricsakos/CCTV_project1/blob/main/images/projekt_4.PNG" width="200"/>

<kbd>![asd](https://github.com/taricsakos/CCTV_project1/blob/main/images/projekt_1.PNG)</kbd>

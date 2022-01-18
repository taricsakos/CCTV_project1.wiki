# A projekt leírása

## Projektünk egy otthoni biztonsági kamerát mutat be, melyet kétféle módban lehet használni: 

1. Egy arcfelismerésre alkalmas biztonsági kamera, melyet célszerű a hát bejáratán kívülre felszerelni, ezzel megtekinthető, hogy csengetéskor / kopogtatáskor egy általunk ismert, vagy nem ismert személy tartózkodik épp az ajtó előtt.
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


***

# Felmerülő problémák

Sajnos az eredeti elképzelést nem sikerült 100%-ban megvalósítani, ugyanis az ötlet az volt, hogy a kamera 1. funkciójában kap még egy extra motort a ház aljára, melyet majd egy okos eszközről / laptopról / egyéb kijelzőkről lehetett volna forgatni jobb-bal irányba (bár ez nem lett végül megvalósítva, a nyomát lehet látni a gombok formájában, mikor az élő kép oldalán vagyunk). Tekintettel, hogy a tervezés pillanatában nagy hiány volt a félvezetőkből, néhány alkatrészre többet kellett várni a megérkezésre, valamint anyagilag is próbáltunk egy bizonyos határt nem átlépni, ugyanis némely alkatrész horribilis árakon szerezhető csak be.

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

***

# Szoftver specifikáció

Az _[Raspberry](https://www.raspberrypi.com/software/)_ hivatalos oldaláról letölthető Imager segítségével a "Raspberry Pi OS (Legacy) with desktop" verziójú OS kerül telepítésre. Esetünkben elég volt a lite verzió, ugyanis csak néhány funkcióra volt szükségünk, nem szerettük volna, ha túl sok a szemét, amely helyet foglal és valószínűleg letiltásra kerülnek.
 
### További használt szoftverek:

* _Windows távoli asztal kapcsolat_
* _MobaXterm_
* _WinSCP_
* _Visual Studio Coda_

# Kódolás

Kódolás során 2 db pythonban vezérlő kód lett megírva, melyek az egyes funkciókat irányítják. Az első funkció kódja a _surveillance.py_ melyben kódon belül
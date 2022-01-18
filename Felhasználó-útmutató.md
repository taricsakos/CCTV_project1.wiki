# Üzemeltetéshez szükséges eszközök

1. _1db laptop / monitor + billentyűzet + egér_
2. _Internet elérés, hogy láthassuk az élő képet (egy hálózaton kell lennie a Pi-nek is és annak a készüléknek melyről az adást megtekintjük)_
3. _Hálózati erőforrás a Pi tápellátásához_
4. _Egy világos környezet, ahol a kamera éjjellátó modul nélkül is képes "látni"_
5. _Jól szellőző környezet, ahol a házon belüli légáramlás kellő hőfokon tud lezajlani_
6. _Szükség esetén egy talapzat, vagy tartó lábak attól függően, hogy hol szeretnénk a kamerát elhelyezni_

# Használat

1. _Helyezzük a készüléket lefedett házzal együtt biztos felületre (ne mozogjon, ne billenjen oldalra) ahol nem érheti fizikai sérülés_
2. _A készülék tápcsatlakozóját helyezzük be a C típusú csatlakozóba majd tegyük áram alá_
3. _Csatlakoztassuk ethernet kábel segítségével készüléket a laptophoz_
4. _Nyissunk egy távoli asztalt, melyre windows felhasználóknak a beépített "Távoli asztali kapcsolat" megfelelő választás, de használható külső szoftver is pl. VNC viever_
5. _Jelentkezzünk be az alapértelmezett felhasználónév + jelszóval (pi + raspberry)_
6. _Nyissuk meg a Pi könyvtárát és indítsuk el a kívánt funkciót: a surveillance.py futtatásakor a mozgásérzékelős biztonsági videót készítő fog elindulni, a main.py futtatásakor pedig elindíthatjuk az élő képhez szükséges oldalt_
7. _Amennyiben az előbbi funkciót indítottuk el, a készülék mozgás érzékelést követően bekapcsolja a kamerát és egy 20 másodperces felvételt készít, melyet ezután formátum konvertálás után email-ben elküld a megadott címre. A videó bármikor megtekinthető, a készülék küldés után automatikusan törli a felvételt tárhely felszabadítás miatt_
8. _Amennyiben az utóbbi funkciót választotta, a Pi IP címét beírva a böngészőbe és utána ":5000"-t írva már láthatjuk is az élő képet_
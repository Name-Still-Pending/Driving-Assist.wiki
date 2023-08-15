# Visualization
## Priredba kode
* Ker modul za vizualizacijo prejema sporočila od video_provider in object_detection, je treba poskrbeti, da zastarele označbe ne bodo izrisane.
* Preverjanje časovnih oznak sporočil
## Procesiranje označb za prednost
* Detekcija vozila označi glede na njihovo relativno pozicijo (levo, desno, nasproti, vštric). Od te klasifikacije je odvisno nadaljnje procesiranje označb.
* naključno inicializirane barve razredov za lažjo razpoznavnost.
### Logika prednosti
* Sistem mora uporabniku prikazati, če ima katero vozilo prednost pred njim. To je odvisno od stanja (položaja) voznika in relativnih položajev (razredov) zaznav.
* Implementacija 2D stalnega slovarčka z vsemi prednostnimi razmerji med voznikom in ostalimi vozili. (položaj voznika je treba določiti ročno s terminalskim vmesnikom). Zanka preveri vse razrede označb v sporočilu detekcije. Če gre za razred vozila, nato preveri matriko prednosti in na vsako označbo izriše, smeri, v kateri ima označeno vozilo prednost pred voznikom (označi vse take smeri, ker nam manjka podatek o smeri zavijanja voznika)
## Procesiranje označb znakov
* Vsak zaznan znak je oznanjen s predvajanjem pripadajočega zvočnega posnetka.
### Vrsta za predvajanje
* Ker se ponavadi zgodi, da je v več slikah zaznan isti znak, je treba poskrbeti, da ne bo oznanjen vsakič.
* Implementacija slovarja, ki za vsak razred znaka hrani časovno označbo zadnje zaznave. Vsakič, ko je razred zaznan, se časovna označba posodobi. Pripadajoči zvok se doda v vrsto za predvajanje, če in samo če je od zadnje zaznave minilo zadosti časa. To poskrbi, da se zvočno opozorilo ne bo predvajalo znova, če detekcija na nekaj sličicah spregleda kakšen znak.
### Predvajanje zvoka
* Predvajanje zvočnih opozoril mora biti sočasno z ostalimi funkcijami.
* Predvajalnik teče na ločeni niti. Če je vrsta za predvajanje prazna, je nit blokirana in se nadaljuje šele, ko je v vrsto nekaj dodano. Ko predvajalnik zaključi z enim opozorilom, predvaja naslednjega v vrsti, dokler se ta na izprazni, nato nit spet blokira.
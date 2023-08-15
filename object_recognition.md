# object_recognition
## Pretvorba izvorne kode
* Ker Prepoznava deluje veliko počasneje od branja videa, je treba zavreči stara obvestila o novih okvirjih.
* Pred na začetku vsake zanke se kliče metoda Kafka odjemalca (seek_to_end)
## Detekcija po meri
* Omogočanje uporabe lastnih uteži.
* Priredba kode tako, da je nevronsko omrežje za prepoznavo (YOLOv5) inicializirano s po meri učenimi utežmi (drugačni parametri funkcije torch.hub.load
* Odstranitev filtra zaznav v izvorni kodi.
* Nove zaznave se združijo v skupine in kodirajo v JSON sporočilo.
## Sočasno izvajanje več detekcij
* Za naloge sistema je treba sočasno izvajati več detekcij z specializiranimi nevronskimi omrežji.
* Vsaka prepoznava z vsakim omrežjem se zažene v svoji niti.

# video_provider
## Predelava izvorne kode
* Kafka sporočilo je treba prirediti tako, da vsebuje zaporedno številko sličice, ki je bila naložena na Redis.
* Sporočilo zdaj sestavimo s slovarjem, ki vsebuje pomen sporočila (id) in zaporedno številko okvirja (dobljeno z metodo get razreda cv2.VideoCapture. Slovar se nato pretvori v JSON format, ta se kodira v UTF-8 in pošlje prek Kafke.
## Dodajanje učinkov
* Prebranim sličicam je treba med branjem in nalaganjem na Redis dodati učinke in omogočiti nadzor hitrosti (FPS).
* Nadzor hitrosti deluje tako, da na koncu obdelave vsakega okvirja zanka zaspi za čas, ki ga določa FPS. Zajemalec posnetka (vc) prebere naslednjo sličico, se mu nastavi čas posnetka tako, da video teče z normalno hitrostjo (ampak z znižanim FPS).
* Ko je sličica prebrana, je preverjeno, ali so posamezni učinki nastavljeni (velikost slike, šum, transponiranje) in jih po potrebi izvede (v tem vrstnem redu)
* Zaradi spreminjanja velikosti in transponiranja je treba v Kafka sporočilo shraniti tudi dimenzije spremenjene sličice, da jo lahko odjemalci pravilno preberejo.
* Uporabniški vmesnik deluje na drugi prek terminala na drugi niti.


# Pregled lastnosti
Sistem je sestavljen iz modulov, ki med sabo komunicirajo prek [https://kafka.apache.org/](Kafke) in prenašajo podatke prek [https://redis.io/](Redisa). Zbiranje metrik delovanje poteka z uporabo [https://prometheus.io/](Prometheusa) in so prikazane z [https://grafana.com/](Grafano). Strežniki za Kafko, Grafano, Prometheus in Redis tečejo z uporabo Docker.

## Moduli
1. video_provider: Bere sličice testnih video posnetkov, dodaja učinke, nalaga sličice na Redis, pošilja obvestila o novih sličicah.
2. object_recognition: Prepoznava objekte na sličicah ter kodira in pošilja označbe prek Redisa.
3. visualization: Prikaz sličic, procesiranje in izris označb, zvočna opozorila.

## Namestitev
### 1. Linux
1. Ustvarite Python navidezno okolje (verzija 3.11+).
    ```
    python -m venv <path/to/new/venv>
    ```
2. Aktivirajte okolje:
    * Linux:
    ```
    <path/to/new/venv>/bin/activate
    ```
    * Windows (uporabite navaden terminal, ne PowerShell):
    ```
    <path/to/new/venv>/bin/Activate
    ```
3. Klonirajte repozitorij in se premaknite vanj.
4. Namestite potrebne pakete:
    ```
    pip install -r requirements.txt
    ```
    Če to ne deluje, poskusite:
    ```
    pip3 install -r requirements.txt
    ```
5. Zgradite Kafka image za Docker (poskrbite, da imate Docker nameščen in da storitev teče):
    * Linux:
    ```
    sudo docker-compose build
    ```
    * Windows:
    ```
    docker-compose up
    ```
## Uporaba
1. Zaženite Docker vsebnike (poskrbite, da imate Docker nameščen in da storitev teče).

    Linux:
    ```
    sudo docker-compose up
    ```
    Windows:
    ```
    docker-compose up
    ```
2. Zaženite python skripte:
    ```
    python object_detection/detection.py
    python video_provider/video_provider.py
    python visualization/visualization.py
    ```
3. V terminalu, kjer teče skripta visualization.py, sledite prikazanemu izbirnemu meniju, da spremenite učinke na posnetku.
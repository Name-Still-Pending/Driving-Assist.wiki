# Pregled lastnosti
Sistem je sestavljen iz modulov, ki med sabo komunicirajo prek [https://kafka.apache.org/](Kafke) in prenašajo podatke prek [https://redis.io/](Redisa). Zbiranje metrik delovanje poteka z uporabo [https://prometheus.io/](Prometheusa) in so prikazane z [https://grafana.com/](Grafano). Strežniki za Kafko, Grafano, Prometheus in Redis tečejo z uporabo Docker.

## Moduli
1. video_provider: Bere sličice testnih video posnetkov, dodaja učinke, nalaga sličice na Redis, pošilja obvestila o novih sličicah.
2. object_recognition: Prepoznava objekte na sličicah ter kodira in pošilja označbe prek Redisa.
3. visualization: Prikaz sličic, procesiranje in izris označb, zvočna opozorila.

## Namestitev


# Pregled lastnosti
Sistem je sestavljen iz modulov, ki med sabo komunicirajo prek [https://kafka.apache.org/](Kafke) in prenašajo podatke prek [https://redis.io/](Redisa). Zbiranje metrik delovanje poteka z uporabo [https://prometheus.io/](Prometheusa) in so prikazane z [https://grafana.com/](Grafano).

## Moduli
1. video_provider: Bere sličice testnih video posnetkov, dodaja učinke, nalaga sličice na Redis, pošilja obvestila o novih sličicah.
2. 
